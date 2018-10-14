## Experiment 1 

### Plan

1. Get an existing gclould persistent-disk that had been created by a previous persistent-volume-claim.
2. Create a kubernetes persistentVolume referencing the disk
3. Create a kubernetes persistentVolumeClaim referencing the persistentVolume
4. mount the Volume against the claim in a deploymetnt.
5. See if you get what you expect.

### Results
This all works. It turns out that the persistentVolumes that are created by a persistentVolumeClaim in the KubeSpawner are actually gcloud compute persistent-disks which live beyond the life of the GKE Cluster. Yay.

### Deployment

Here is a deployment that references a disk from early 2018, `gke-jupyterhub-d325632-pvc-1d3b7d1f-e096-11e7-928f-42010a8a0070` that was created by a pvc from a jupyterhub before.

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: notebook-test-jdr
spec:
  storageClassName: ""
  capacity:
    storage: 10G
  accessModes:
    - ReadWriteOnce
  gcePersistentDisk:
    pdName: gke-jupyterhub-d325632-pvc-1d3b7d1f-e096-11e7-928f-42010a8a0070
    fsType: ext4
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: notebook-test-jdr-claim
spec:
  storageClassName: ""
  volumeName: notebook-test-jdr
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10G
---
apiVersion: apps/v1beta2
kind: Deployment
metadata:
  name: notebook-test-jdr
spec:
  replicas: 1
  selector:
    matchLabels: 
      app: kuard
  template:
    metadata:
      labels:
        app: kuard
    spec:
      volumes:
        - name: notebook-test-jdr-volume
          persistentVolumeClaim:
            claimName: notebook-test-jdr-claim
      containers:
        - name: notebook-test-jdr
          image: gcr.io/kuar-demo/kuard-amd64:1
          volumeMounts:
          - name: notebook-test-jdr-volume
            mountPath: /notebooks
```


