# EBS Persistent Volumes on EKS — Static & Dynamic Provisioning

This guide walks through creating a Pod backed by an EBS-backed PersistentVolume using
both **static provisioning** (you create the EBS volume yourself) and **dynamic
provisioning** (a StorageClass provisions the volume on demand).

> **Prerequisite:** The [AWS EBS CSI driver](https://github.com/kubernetes-sigs/aws-ebs-csi-driver)
> must be installed on the cluster and its IAM permissions configured, otherwise the PV
> will not attach.

---

## Part 1 — Static Provisioning

You manually create the EBS volume and bind it to a PV.

### Step 1: Create an EBS volume using the AWS CLI

```bash
aws ec2 create-volume \
  --size 10 \
  --region us-east-1 \
  --availability-zone us-east-1a \
  --volume-type gp2
```

> **Note:** The volume's Availability Zone (`us-east-1a`) must match the zone where your
> pod will be scheduled. EBS volumes are AZ-scoped and cannot cross zones.

### Step 2: Copy the volume ID and create the PV, PVC, and Pod

Take the `VolumeId` (e.g. `vol-0abc123...`) from the previous command's output and
substitute it for `<vol-id>` below.

```bash
cat <<EOF | kubectl apply -f -
# Create a PersistentVolume (PV)
apiVersion: v1
kind: PersistentVolume
metadata:
  name: ebs-pv
spec:
  capacity:
    storage: 10Gi
  volumeMode: Filesystem
  accessModes:
    - ReadWriteOnce
  csi:
    driver: ebs.csi.aws.com
    fsType: ext4
    volumeHandle: <vol-id>
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: topology.kubernetes.io/zone
              operator: In
              values:
                - us-east-1a
---
# Create a PersistentVolumeClaim (PVC)
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: ebs-pvc
spec:
  storageClassName: ""
  volumeName: ebs-pv
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
---
# Create a pod using the PVC
apiVersion: v1
kind: Pod
metadata:
  name: ebs-pod
spec:
  nodeSelector:
    topology.kubernetes.io/zone: us-east-1a
  containers:
  - name: app
    image: busybox
    command: [ "sh", "-c", "echo Hello Kubernetes! && sleep 3600" ]
    volumeMounts:
    - mountPath: "/data"
      name: ebs-storage
  volumes:
  - name: ebs-storage
    persistentVolumeClaim:
      claimName: ebs-pvc
EOF
```

**Key points:**
- `storageClassName: ""` on the PVC disables dynamic provisioning so it binds to the
  pre-created PV named by `volumeName: ebs-pv`.
- `nodeAffinity` on the PV and `nodeSelector` on the Pod both pin to `us-east-1a` so the
  pod lands in the same AZ as the EBS volume.

### Verify

```bash
kubectl get pv ebs-pv
kubectl get pvc ebs-pvc
kubectl get pod ebs-pod
kubectl exec ebs-pod -- ls /data
```

---

## Part 2 — Dynamic Provisioning

Instead of creating the EBS volume by hand, define a StorageClass and let the CSI driver
provision the volume automatically when a pod needs it.

### Step 1: Create a StorageClass

```bash
cat <<EOF | kubectl apply -f -
# Create a StorageClass
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-sc
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer
EOF
```

> `volumeBindingMode: WaitForFirstConsumer` delays volume creation until a pod using the
> PVC is scheduled, so the EBS volume is provisioned in the correct AZ.

### Step 2: Create a PVC and Pod that use the StorageClass

```bash
cat <<EOF | kubectl apply -f -
# PVC
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: ebs-pvc-new
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: ebs-sc
  resources:
    requests:
      storage: 10Gi
---
# Re-deploy pod
apiVersion: v1
kind: Pod
metadata:
  name: ebs-pod-new
spec:
  containers:
  - name: app
    image: busybox
    command: [ "sh", "-c", "echo Hello Kubernetes! && sleep 3600" ]
    volumeMounts:
    - mountPath: "/data"
      name: ebs-storage
  volumes:
  - name: ebs-storage
    persistentVolumeClaim:
      claimName: ebs-pvc-new
EOF
```

### Verify

```bash
kubectl get sc ebs-sc
kubectl get pvc ebs-pvc-new
kubectl get pv          # a PV is auto-created once the pod schedules
kubectl get pod ebs-pod-new
```

---

## Cleanup

```bash
# Dynamic resources
kubectl delete pod ebs-pod-new
kubectl delete pvc ebs-pvc-new        # deletes the auto-provisioned EBS volume
kubectl delete sc ebs-sc

# Static resources
kubectl delete pod ebs-pod
kubectl delete pvc ebs-pvc
kubectl delete pv ebs-pv

# The statically created EBS volume is NOT deleted by kubectl — remove it manually:
aws ec2 delete-volume --volume-id <vol-id> --region us-east-1
```

## Static vs. Dynamic — at a glance

| | Static | Dynamic |
|---|---|---|
| Who creates the EBS volume | You (AWS CLI) | CSI driver / StorageClass |
| PV object | You define it | Auto-created |
| `storageClassName` on PVC | `""` (empty) | name of the StorageClass |
| AZ placement | You pin it via `nodeAffinity` | Handled by `WaitForFirstConsumer` |
| Cleanup of EBS volume | Manual (`aws ec2 delete-volume`) | Automatic on PVC delete |
