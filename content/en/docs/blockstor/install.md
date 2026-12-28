---
title: "Руководство по установке"
linkTitle: "Руководство по установке"
description: "Руководство по установке"
weight: 10
---

# Blockstor: руководство по установке

## Область применения

Пример использует ZFS, DRBD, три узла и две реплики данных на том. Не применяйте эти шаги для переключения кластера с действующими томами LINSTOR: используйте руководство по миграции.

## 1. Подготовьте кластер

- Подготовьте три рабочих Linux-узла. На них должны быть загружены модуль DRBD 9 и, для этого примера, модуль ZFS. На Talos документация указывает расширения `siderolabs/drbd` и `siderolabs/zfs`. Пользовательские утилиты DRBD, LVM, cryptsetup и ZFS входят в образ сателлита.
- Выделите по одному свободному блочному устройству на каждом узле и проверьте, что адреса узлов доступны друг другу для DRBD. Подготовьте доступ к образам GHCR.
- Установите cert-manager; подготовьте `git`, `kubectl` с административным доступом и Go для сборки CLI либо возьмите соответствующий бинарный файл выпуска.

```bash
kubectl config current-context
kubectl get nodes -o wide
kubectl get crd certificates.cert-manager.io issuers.cert-manager.io
```

## 2. Разверните компоненты

```bash
VERSION=0.4.1
git clone https://github.com/cozystack/blockstor.git
cd blockstor
git checkout "v${VERSION}"
mkdir -p rendered
for f in blockstor-deploy.yaml blockstor-apiserver-tls.yaml blockstor-apiserver-deploy.yaml blockstor-satellite-daemonset.yaml; do
  sed -e "s#__REGISTRY__/\(blockstor-[a-z]*\):dev#ghcr.io/cozystack/\1:${VERSION}#" "stand/$f" > "rendered/$f"
done
grep -n 'image:' rendered/*.yaml
```

Перед применением проверьте, что файлы не пусты и ссылки на образы Blockstor указывают на нужный тег. Выполняйте дальнейшие команды последовательно и остановитесь, если какая-либо завершится ошибкой.

```bash
kubectl apply -f config/crd/bases/
kubectl apply -f rendered/blockstor-deploy.yaml
kubectl apply -f rendered/blockstor-apiserver-tls.yaml
kubectl apply -f rendered/blockstor-apiserver-deploy.yaml
kubectl apply -f rendered/blockstor-satellite-daemonset.yaml
kubectl -n blockstor-system rollout status deploy/blockstor-controller --timeout=5m
kubectl -n blockstor-system rollout status deploy/blockstor-apiserver --timeout=5m
kubectl -n blockstor-system rollout status daemonset/blockstor-satellite --timeout=5m
kubectl -n blockstor-system get pods -o wide
kubectl -n blockstor-system get certificates
```

Убедитесь, что сертификаты готовы, а сателлиты запущены на всех выбранных узлах хранения. Если нет, проверьте события, состояние cert-manager и журналы проблемного компонента, прежде чем регистрировать диски.

## 3. Зарегистрируйте узлы и пулы

```bash
go install github.com/cozystack/blockstor/cmd/blockstor@v0.4.1
blockstor node create worker-1 10.0.0.11
blockstor node create worker-2 10.0.0.12
blockstor node create worker-3 10.0.0.13
```

Замените имена и адреса значениями из своего кластера. Имена должны совпадать с именами узлов Kubernetes, адреса — быть доступными для репликации. CLI читает kubeconfig; убедитесь, что бинарный файл доступен в `PATH`.

> **Внимание:** `create-device-pool` очищает указанное устройство. Проверьте диск на каждом узле по размеру, серийному номеру и назначению. `/dev/sdb` — только пример. Для уже подготовленного пула не запускайте форматирование: зарегистрируйте существующий пул через `blockstor storage-pool create`, сверив параметры провайдера с `--help`.

```bash
blockstor physical-storage create-device-pool zfs worker-1 /dev/sdb --pool-name data
blockstor physical-storage create-device-pool zfs worker-2 /dev/sdb --pool-name data
blockstor physical-storage create-device-pool zfs worker-3 /dev/sdb --pool-name data
blockstor node list
blockstor storage-pool list
```

Ожидаемый результат: узлы `ONLINE`, а для пулов `data` видна свободная и общая ёмкость.

## 4. Подключите CSI через Piraeus Operator

Пример размещает оператор в `blockstor-system` рядом с Issuer. Он предназначен для новой установки; не развёртывайте второй оператор поверх действующего Piraeus без отдельного плана миграции.

```bash
mkdir -p piraeus-operator
cat > piraeus-operator/kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: blockstor-system
resources:
  - https://github.com/piraeusdatastore/piraeus-operator//config/default?ref=v2.10.0
patches:
  - target:
      kind: Namespace
    patch: |-
      $patch: delete
      apiVersion: v1
      kind: Namespace
      metadata:
        name: unused
EOF
kubectl apply --server-side -k piraeus-operator
kubectl -n blockstor-system wait deploy/piraeus-operator-controller-manager --for=condition=Available --timeout=5m
kubectl apply -f - <<'EOF'
apiVersion: piraeus.io/v1
kind: LinstorCluster
metadata:
  name: linstorcluster
spec:
  externalController:
    url: https://blockstor-apiserver.blockstor-system.svc:3371
  apiTLS:
    certManager:
      name: blockstor-api-ca
      kind: Issuer
EOF
kubectl get linstorcluster
kubectl -n blockstor-system get pods,certificates
```

Во внешнем режиме CSI обращается к Blockstor; отдельные `linstor-controller` и `linstor-satellite` для этой установки не нужны. Не переносите приватный ключ CA в другие пространства имён без необходимости. Если CSI устанавливается вручную, используйте [схему подключения обоих компонентов CSI по mTLS](https://blockstor.org/docs/csi/).

## 5. Проверьте создание и запись тома

Сохраните пример как `blockstor-smoke.yaml`:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: blockstor-replicated
provisioner: linstor.csi.linbit.com
parameters:
  linstor.csi.linbit.com/storagePool: "data"
  linstor.csi.linbit.com/placementCount: "2"
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: blockstor-test
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: blockstor-replicated
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: blockstor-test
spec:
  restartPolicy: Never
  containers:
    - name: test
      image: busybox:1.36
      command: ["sh", "-c", "echo blockstor-ok > /data/check && cat /data/check && sleep 3600"]
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: blockstor-test
```

```bash
kubectl apply -f blockstor-smoke.yaml
kubectl wait pod/blockstor-test --for=condition=Ready --timeout=5m
kubectl get pvc blockstor-test
kubectl logs blockstor-test
blockstor resource list
```

Ожидается PVC в статусе `Bound`, строка `blockstor-ok` и две реплики с данными для ресурса. До планирования пода PVC с `WaitForFirstConsumer` может оставаться в статусе `Pending`. После проверки удалите тестовый под, затем тестовый PVC, если его данные больше не нужны. Не удаляйте рабочие PVC: политика возврата `Delete` приводит к удалению соответствующего тома.
