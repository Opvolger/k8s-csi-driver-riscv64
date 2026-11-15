# RISCV64 SMB CSI

I wanted to install a CSI provider on my k0s riscv64 cluster. This wasn't possible because Kubernetes doesn't officially support riscv64 yet. With minimal changes to the Docker files, I managed to compile the SMB and ISCSI riscv64.

Ultimately, I opted to run my cluster with an SMB share and didn't test the ISCSI.

Besides the CSI drivers this repo also builds riscv64 images of [cert-manager](https://github.com/cert-manager/cert-manager) (`cert-manager-controller`, `cert-manager-cainjector`, `cert-manager-webhook`, `cert-manager-acmesolver` and `cert-manager-startupapicheck`) , of the [TransIP DNS01 webhook](https://github.com/demeesterdev/cert-manager-webhook-transip) (`cert-manager-webhook-transip`) and of [MetalLB](https://github.com/metallb/metallb) (`metallb-controller` and `metallb-speaker`).

## Pull Requests

TODO, add list of open pull-requests

## Build of K8s CSI for amd64/arm64 and riscv64

First fix running qemu for multi arch docker builds [multi arch docker](https://github.com/tonistiigi/binfmt)

```bash
# enable (docker) qemu for running commands in different architectures
docker run --privileged --rm tonistiigi/binfmt --install all

# clone project
git clone https://github.com/Opvolger/k8s-csi-driver-riscv64.git
cd k8s-csi-driver-riscv64
# Login to docker
docker login
# Build the images (change 'opvolger' to your docker username or register with username)
DOCKER_REGISTRY_NAME=opvolger make docker_images
```

## Image versions

The images are rebuilt every Monday by the GitHub pipeline, always from the newest `release-X.Y` branch of each repo (`csi-driver-iscsi` is built from `master`). The versions in the `values.yaml` examples below can therefore be older than the newest images. Check [Docker Hub](https://hub.docker.com/u/opvolger) for the current tags:

- sidecars (`csi-provisioner`, `csi-resizer`, `csi-snapshotter`, `snapshot-controller`, `livenessprobe`, `csi-node-driver-registrar`): `X.Y-canary`, where `X.Y` is the release branch (e.g. `release-6.3` gives `6.3-canary`)
- `nfsplugin` and `smbplugin`: the version of the release branch (e.g. `v4.13.4`); use the same version for the helm chart `--version`
- `iscsiplugin`: `canary`
- `cert-manager-controller`, `cert-manager-cainjector`, `cert-manager-webhook`, `cert-manager-acmesolver` and `cert-manager-startupapicheck`: the newest release tag of cert-manager (e.g. `v1.21.2`); use the same version for the helm chart `--version`
- `cert-manager-webhook-transip`: the newest release tag (e.g. `v0.1.4`), also pushed without `v` (e.g. `0.1.4`)
- `metallb-controller` and `metallb-speaker`: the newest release tag of metallb (e.g. `v0.16.2`); use the same version (without `v`) for the helm chart `--version`

To build a fixed branch, override its variable, example:

```bash
make docker_csi_resizer CSI_RESIZER_BRANCH=release-2.2
```

cert-manager, cert-manager-webhook-transip and metallb are built from a release tag instead of a branch, example:

```bash
make docker_cert_manager CERT_MANAGER_TAG=v1.20.0
make docker_cert_manager_webhook_transip CERT_MANAGER_WEBHOOK_TRANSIP_TAG=v0.1.3
make docker_metallb METALLB_TAG=v0.16.1
```

To build only some of the cert-manager images, set `CERT_MANAGER_BINS`, example:

```bash
make docker_cert_manager CERT_MANAGER_BINS="controller cainjector webhook"
```

## Deploy CSI NFS

values.yaml:

```yaml
image:
    baseRepo: opvolger
    nfs:
        repository: /nfsplugin
        tag: v4.13.4
        pullPolicy: IfNotPresent
    csiProvisioner:
        repository: /csi-provisioner
        tag: 6.3-canary
        pullPolicy: IfNotPresent
    csiResizer:
        repository: /csi-resizer
        tag: 2.3-canary
        pullPolicy: IfNotPresent
    csiSnapshotter:
        repository: /csi-snapshotter
        tag: 8.6-canary
        pullPolicy: IfNotPresent
    livenessProbe:
        repository: /livenessprobe
        tag: 2.20-canary
        pullPolicy: IfNotPresent
    nodeDriverRegistrar:
        repository: /csi-node-driver-registrar
        tag: 2.18-canary
        pullPolicy: IfNotPresent
    externalSnapshotter:
        repository: /snapshot-controller
        tag: 8.6-canary
        pullPolicy: IfNotPresent
# for k0s change the kubelet path
kubeletDir: /var/lib/k0s/kubelet
```

```bash
helm repo add csi-driver-nfs https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/master/charts
helm install csi-driver-nfs csi-driver-nfs/csi-driver-nfs --namespace kube-system --version 4.13.4 --values values.yaml
```

## Deploy CSI SMB

values.yaml:

```yaml
image:
  baseRepo: opvolger
  smb:
    repository: /smbplugin # done
    tag: v1.20.3
    pullPolicy: IfNotPresent
  csiProvisioner:
    repository: /csi-provisioner # done
    tag: 6.3-canary
    pullPolicy: IfNotPresent
  csiResizer:
    repository: /csi-resizer # done
    tag: 2.3-canary
    pullPolicy: IfNotPresent
  livenessProbe:
    repository: /livenessprobe # done
    tag: 2.20-canary
    pullPolicy: IfNotPresent
  nodeDriverRegistrar:
    repository: /csi-node-driver-registrar  # done
    tag: 2.18-canary
    pullPolicy: IfNotPresent
  csiproxy:
    repository: ghcr.io/kubernetes-sigs/sig-windows/csi-proxy  # not needed only windows
    tag: v1.1.2
    pullPolicy: IfNotPresent
# for k0s change the kubelet path
linux:
    kubelet: /var/lib/k0s/kubelet
windows:
    kubelet: 'C:\\var\\lib\\k0s\\kubelet'
```

```bash
helm repo add csi-driver-smb https://raw.githubusercontent.com/kubernetes-csi/csi-driver-smb/master/charts
helm install csi-driver-smb csi-driver-smb/csi-driver-smb --namespace kube-system --version 1.20.3 --values values.yaml
```

## Use CSI SMB

See github [https://github.com/kubernetes-csi/csi-driver-smb/blob/release-1.20/deploy/example/e2e_usage.md]

Tested on linux/amd64, linux/arm64 and linux/riscv64

Here you see (debug kernel options, riscv64 with serial output)

```bash
sfvf2lite login: opvolger
Password: 
Linux sfvf2lite 6.19.0 #4 SMP PREEMPT_DYNAMIC Wed Feb 11 17:55:54 CET 2026 riscv64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
opvolger@sfvf2lite:~$ [   47.494639] kube-bridge: port 1(vethdc1c21c8) entered blocking state
[   47.515393] kube-bridge: port 1(vethdc1c21c8) entered disabled state
[   47.544599] vethdc1c21c8: entered allmulticast mode
[   47.558788] vethdc1c21c8: entered promiscuous mode
[   47.565077] kube-bridge: port 2(veth51f3ed1e) entered blocking state
[   47.579886] kube-bridge: port 2(veth51f3ed1e) entered disabled state
[   47.588358] veth51f3ed1e: entered allmulticast mode
[   47.604744] veth51f3ed1e: entered promiscuous mode
[   47.668459] kube-bridge: port 1(vethdc1c21c8) entered blocking state
[   47.674916] kube-bridge: port 1(vethdc1c21c8) entered forwarding state
[   47.754553] kube-bridge: port 2(veth51f3ed1e) entered blocking state
[   47.761010] kube-bridge: port 2(veth51f3ed1e) entered forwarding state
[   71.231896] CIFS: No dialect specified on mount. Default has changed to a more secure dialect, SMB2.1 or later (e.g. SMB3.1.1), from CIFS (SMB1). To use the less secure SMB1 dialect to access old servers which do not support SMB3.1.1 (or even SMB3 or SMB2.1) specify vers=1.0 on mount.
[   71.257182] CIFS: enabling forceuid mount option implicitly because uid= option is specified
[   71.265666] CIFS: enabling forcegid mount option implicitly because gid= option is specified
[   71.274146] CIFS: Attempting to mount //192.168.2.203/kubernetes
```

## Deploy cert-manager

values.yaml:

```yaml
crds:
  enabled: true
image:
  repository: opvolger/cert-manager-controller
webhook:
  image:
    repository: opvolger/cert-manager-webhook
cainjector:
  image:
    repository: opvolger/cert-manager-cainjector
# used for HTTP01 challenges
acmesolver:
  image:
    repository: opvolger/cert-manager-acmesolver
# helm post-install check
startupapicheck:
  image:
    repository: opvolger/cert-manager-startupapicheck
```

The image tag defaults to the version of the helm chart, so use the same version as the images.

```bash
helm repo add jetstack https://charts.jetstack.io
helm install cert-manager jetstack/cert-manager --namespace cert-manager --create-namespace --version v1.21.2 --values values.yaml
```

## Deploy cert-manager-webhook-transip

values.yaml:

```yaml
image:
  repository: opvolger/cert-manager-webhook-transip
  tag: 0.1.4
  pullPolicy: IfNotPresent
```

```bash
helm repo add cert-manager-webhook-transip https://demeester.dev/cert-manager-webhook-transip
helm install cert-manager-webhook-transip cert-manager-webhook-transip/cert-manager-webhook-transip --namespace cert-manager --values values.yaml
```

See [cert-manager-webhook-transip](https://github.com/demeesterdev/cert-manager-webhook-transip#issuer) for the `ClusterIssuer` and the TransIP credentials secret.

## Deploy MetalLB

values.yaml (only L2 mode: there are no riscv64 images of FRR and frr-k8s, needed for BGP):

```yaml
controller:
  image:
    repository: opvolger/metallb-controller
    tag: v0.16.2
speaker:
  frr:
    enabled: false
  image:
    repository: opvolger/metallb-speaker
    tag: v0.16.2
frrk8s:
  enabled: false
```

```bash
helm repo add metallb https://metallb.github.io/metallb
helm install metallb metallb/metallb --namespace metallb-system --create-namespace --version 0.16.2 --values values.yaml
```

## Deploy CSI ISCSI

UNTESTED!

See [install-driver.sh](https://github.com/kubernetes-csi/csi-driver-iscsi/blob/master/deploy/install-driver.sh)

Download `csi-iscsi-driverinfo.yaml` and `csi-iscsi-node.yaml` from the repo.
Edit `csi-iscsi-node.yaml` and change the docker image repo and tags

example:

```yaml
---
# This YAML file contains driver-registrar & csi driver nodeplugin API objects
# that are necessary to run CSI nodeplugin for iscsi
kind: DaemonSet
apiVersion: apps/v1
metadata:
  name: csi-iscsi-node
  namespace: kube-system
spec:
  selector:
    matchLabels:
      app: csi-iscsi-node
  template:
    metadata:
      labels:
        app: csi-iscsi-node
    spec:
      hostNetwork: true  # original iscsi connection would be broken without hostNetwork setting
      dnsPolicy: ClusterFirstWithHostNet  # available values: Default, ClusterFirstWithHostNet, ClusterFirst
      nodeSelector:
        kubernetes.io/os: linux
      containers:
        - name: liveness-probe
          image: opvolger/livenessprobe:2.20-canary # changed
          args:
            - --csi-address=/csi/csi.sock
            - --probe-timeout=3s
            - --health-port=29753
            - --v=2
          volumeMounts:
            - name: socket-dir
              mountPath: /csi
          resources:
            limits:
              memory: 100Mi
            requests:
              cpu: 10m
              memory: 20Mi
        - name: node-driver-registrar
          # This is necessary only for systems with SELinux, where
          # non-privileged sidecar containers cannot access unix domain socket
          # created by privileged CSI driver container.
          securityContext:
            privileged: true
          image: opvolger/csi-node-driver-registrar:2.18-canary # changed
          args:
            - --v=2
            - --csi-address=/csi/csi.sock
            - --kubelet-registration-path=/var/lib/kubelet/plugins/iscsi.csi.k8s.io/csi.sock
          env:
            - name: KUBE_NODE_NAME
              valueFrom:
                fieldRef:
                  fieldPath: spec.nodeName
          volumeMounts:
            - name: socket-dir
              mountPath: /csi
            - name: registration-dir
              mountPath: /registration
          resources:
            limits:
              memory: 200Mi
            requests:
              cpu: 10m
              memory: 20Mi
        - name: iscsi
          securityContext:
            privileged: true
            capabilities:
              add: ["SYS_ADMIN"]
            allowPrivilegeEscalation: true
          image: opvolger/iscsiplugin:canary
          args:
            - "--nodeid=$(NODE_ID)"
            - "--endpoint=$(CSI_ENDPOINT)"
            - "--v=5"
          env:
            - name: NODE_ID
              valueFrom:
                fieldRef:
                  fieldPath: spec.nodeName
            - name: CSI_ENDPOINT
              value: unix:///csi/csi.sock
          ports:
            - containerPort: 29753
              name: healthz
              protocol: TCP
          livenessProbe:
            failureThreshold: 5
            httpGet:
              path: /healthz
              port: healthz
            initialDelaySeconds: 30
            timeoutSeconds: 10
            periodSeconds: 30
          imagePullPolicy: "IfNotPresent"
          volumeMounts:
            - name: socket-dir
              mountPath: /csi
            - name: mountpoint-dir
              mountPath: /var/lib/kubelet/
              mountPropagation: Bidirectional
            - name: host-dev
              mountPath: /dev
            - name: host-root
              mountPath: /host
              mountPropagation: "HostToContainer"
            - name: chroot-iscsiadm
              mountPath: /sbin/iscsiadm
              subPath: iscsiadm
            - name: iscsi-csi-run-dir
              mountPath: /var/run/iscsi.csi.k8s.io
          resources:
            limits:
              memory: 300Mi
            requests:
              cpu: 10m
              memory: 20Mi
      volumes:
        - name: socket-dir
          hostPath:
            path: /var/lib/kubelet/plugins/iscsi.csi.k8s.io
            type: DirectoryOrCreate
        - name: mountpoint-dir
          hostPath:
            path: /var/lib/kubelet/
            type: DirectoryOrCreate
        - name: registration-dir
          hostPath:
            path: /var/lib/kubelet/plugins_registry
            type: DirectoryOrCreate
        - name: host-dev
          hostPath:
            path: /dev
        - name: host-root
          hostPath:
            path: /
            type: Directory
        - name: chroot-iscsiadm
          configMap:
            defaultMode: 0555
            name: configmap-csi-iscsiadm
        - name: iscsi-csi-run-dir
          hostPath:
            path: /var/run/iscsi.csi.k8s.io
---
kind: ConfigMap
apiVersion: v1
metadata:
  name: configmap-csi-iscsiadm
  namespace: kube-system
data:
  iscsiadm: |
    #!/bin/sh
    if [ -x /host/sbin/iscsiadm ]; then
      chroot /host /sbin/iscsiadm "$@"
    elif [ -x /host/usr/local/sbin/iscsiadm ]; then
      chroot /host /usr/local/sbin/iscsiadm "$@"
    elif [ -x /host/bin/iscsiadm ]; then
      chroot /host /bin/iscsiadm "$@"
    elif [ -x /host/usr/local/bin/iscsiadm ]; then
      chroot /host /usr/local/bin/iscsiadm "$@"
    else
      chroot /host iscsiadm "$@"
    fi
---
```
