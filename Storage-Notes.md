## Notebook vs Notebook directory storage

In some ways it would be nice to have identifiable access to each notebook in a way that allow for sharing each notebook to any user. Notebook directories would then a a reference for each of these. It's like that the storage abstraction in the jupyter notebook would enable this. Of course really then you also want versioning and a full commit history associated with that, in which case your notebook abstraction might as well be a single file git repo.

The database approach with each notebook being an db blob is like this as well. There is some undoubtedly some power to it, but it doesn't really map to current use patterns with directories of notebook files and repos of notebooks files being the norm.

In the pure notebook case the directory becomes more of an abstraction than a physical reality, which, again, may be supported by the notebook storage abstraction. 

This needs more thought.

## Notes on durable notebook directory storage

### Features

Goals
1. Make notebook storage independent of / durable beyond cluster lifetime.
2. Enable an easy way to apply a back up to a users notebook storage
3. Whatever we leverage it would be nice if we could sharing
   1. Of notebooks.
   2. Of data.

#### Remote storage

It would be ideal if we could setup auto backups to one or all of:
* S3
* Google Cloud Storage
* Dropbox
* Box

In addition we could/should add a feature that enables GIT integration. Some thoughts:
* Enable a UI that provides for clone/push/pull of github repos to the notebook directory.
* Enable a specific notebook directory that one button pulls, and one button commits pushes the entire directory.
* Just put git on the image and let people clone repos that way through a terminal window.

### GCE Persistent Disks and GKE PersistentVolumes and PersistentVolumeClaims

Google Cloud has durable storage called persistent disks. Kubernetes will reference this storage with a `PersistentVolume`. A kubernetes `PersistentVolumeClaim`can either statically reference a `PersistentVolume` or dynamically create one. The `KubeSpawner` will ensure that a PVC exists to satisfy the notebooks requirements, and will create one if it doesn't already exist - KubeSpawner looks for a PVC with a particular naming convention based on the user, and configurable.

This is all well and good, accept that the name of the persistent disk that is created to satisfy a PVC is named if not entirely arbitrarily at least not under our control.

For example, with an PV (and underlying persistent disk) created dynamically from a PVC:

* The GKE cluster name = storage-test
* The pvc name = notebook-test-jdr-claim
* The pv name = pvc-734b9f65-cf4f-11e8-9e62-42010a8a0023
* The persistent disk name = gke-storage-test-b1587-pvc-734b9f65-cf4f-11e8-9e62-42010a8a0023

Also:

The description field from `gcloud compute disks describe gke-storage-test-b1587-pvc-734b9f65-cf4f-11e8-9e62-42010a8a0023` appears to be JSON and looks something like:

```json
{
  "kubernetes.io/created-for/pv/name":"pvc-734b9f65-cf4f-11e8-9e62-42010a8a0023",
  "kubernetes.io/created-for/pvc/name":"notebook-test-jdr-claim",
  "kubernetes.io/created-for/pvc/namespace":"default"
}
```
### Scenarios

#### New Cluster with Old Notebook directory. Cluster and PD in the same zone.

1. Find the GCE persistent disk (PD) (and it's name) that you want to use as the notebook directory for a user in the new cluster.
2. Create a PV referencing the old PD name in new cluster
3. Delete the existing PVC for the user in question (if there is a PVC).
4. Create a PVC referencing the new PV in the new cluster. The name of the PVC must be in the same form as the pvc_template in KubeSpanwer. 
5. Login as the user in question and KubeSpawner should mount the the old notebook directory.

#### Restore Notebook Directory from a snapshot

1. Create a PD from the snapshot.
2. Create a PV referencing the PD.
3. Delete the existing PVC
4. Create a PVC referencing the new PV, with the appropriate name.
5. Bob's your uncle.

#### Use an existing PD as a notebook directory with PD in a different zone from the cluster
1. Create a snapshot of the PD
2. Do restore Notebook Directory from a snapshot.

#### Disk management service

* List the current PDs by user
  * Get a list of all PDs.
  * From the description in a PD e.g. "kubernetes.io/created-for/pvc/name":"notebook-test-jdr-claim"
  * Get the the original pvc-name and apply the pvc_template pattern to pull out the name.
  * This would be made much easier with a DB of PVC -> user mappings, which included the user -> PVC -> PD
* List the current PV/PVCs by user
  * Get the list from kubernetes
* Create a PVC for the PD with a user-name and PD name
* Create a PVC from a Snapshot with a snapshot name and the user name.
* Snapshot a users notebook directory.

### Snapshots

We could take snapshots on cull or crash with a post container.
We'd need a database of snapshots to user mappings.

[GCP snapshots](https://cloud.google.com/compute/docs/disks/create-snapshots) on persistent Disks.
* Are incremental, so costs seems not to high.
* Snapshots _can_ be taken from disks that are in use, though there is some risk of indeterminate state. Seems risky.
* Since these are incremental, if you delete snapshots, you must make sure to get a full one before you delete the old one.
* Find out about if the disks are mounted with discard or not (else use fstrim)
* Probably a good idea to run `sudo sync` before a snapshot.
* Alternatively could run `fsfreeze`

This should take a regional snapshot

```
POST https://www.googleapis.com/compute/v1/projects/[PROJECT_ID]/regions/[REGION]/disks/[DISK_NAME]/createSnapshot
```
This should take a zonal snapshot

```
POST https://www.googleapis.com/compute/v1/projects/[PROJECT_ID]/zones/[ZONE]/disks/[DISK_NAME]/createSnapshot
```

There doesn't seem to be a curl version for restore but you can use the command line to do this:
```bash
$ gcloud compute disks create [DISK_NAME] --size=[DISK_SIZE] --source-snapshot=[SNAPSHOT_NAME] --type=[DISK_TYPE]
```
The next trick is to use this to satisfy a the relevant kubernetes `persistentVolumeClaim`.

There is an [example](https://cloud.google.com/kubernetes-engine/docs/how-to/persistent-volumes/preexisting-pd) of creating a persistentVolume from a persistent disk. These have to be in the same zone.

Here is the manifest for, assuming we have a disk named `pd-name`:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-demo
spec:
  storageClassName: ""
  capacity:
    storage: 500G
  accessModes:
    - ReadWriteOnce
  gcePersistentDisk:
    pdName: pd-name
    fsType: ext4
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pv-claim-demo
spec:
  # It's necessary to specify "" as the storageClassName
  # so that the default storage class won't be used, see
  # https://kubernetes.io/docs/concepts/storage/persistent-volumes/#class-1
  storageClassName: ""
  volumeName: pv-demo
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 500G
``` 

This kind of scenario seems to be contemplated by `KubeSpanwer`.
Here is the relevant configuration:

```python
# And the volume and volume mounts.
home_volume_name = 'home'
pvc_name_template = config.hub.spawner.storage.pvc_name_template

c.KubeSpanwer.pvc_name_template = pvc_name_template
c.KubeSpawner.volumes = [{
    'name': home_volume_name,
    'persistentVolumeClaim': {
        'claimName': pvc_name_template
    }
}]
c.KubeSpawner.volume_mounts = [{
    'name': home_volume_name,
    'mountPath': '/home/jovyan'
}]
```



#### Workflow

So what would this look like

1. Create a disk for notebook use, rather than use a default PVC disk. This mostly to make naming work?
2. Bind that to the claim for the container via the name.
3. From time to time take snapshots.
4. Importantly this should keep the disk from being bound to the cluster!
5. Restores would have to be done by hand.

The biggest change that from how it's currently done, is that the disk creation is automatic with the PVC approach. So that would have to get taken care of on user provisioning. I expect that the time has come to manage a user database, though I wonder if auth0 can be used.

Somehow, though the connection between the Authenticator and the Spawner is going to get modified for this I expect.


### DB Storage

We could go the route of the db-storage class. There is a more general statement here and that is use the Jupyter Notebook storage mechanisms to incorporate solutions directly into the notebooks. This is in contrast to the _sidecar_ approach of snapshots or moving files around to dropbox or S3 outside of the notebook itself.

## Google Storage

[Google Storage options](https://cloud.google.com/compute/docs/disks/):
for durable block storage (attachable to a pv as opposed to Cloud Storage) there is Zonal, Regional storage and there is standard persistent disk and SSD persistent disk. There is also transient block storage which are local SSD (both scsi and nvme).

Performance is as expected higher for Regional vs Zonal, and higher for SSD vs. standard.
[Pricing](https://cloud.google.com/compute/pricing#disk), as expected, is higher for SSD (about 4x), higher for regional (about 2x).

Further, the claim is that for under 200G the standard drives performer poorly.

### Creating a persistent disk

```bash
gcloud compute disks create notebook-storage-jdr --size=10Gi --type=pd-standard --zone=us-west1-b
WARNING: You have selected a disk size of under [200GB]. This may result in poor I/O performance. For more information, see: https://developers.google.com/compute/docs/disks#performance.
Created [https://www.googleapis.com/compute/v1/projects/momentlabs-jupyter/zones/us-west1-b/disks/notebook-storage-jdr].
NAME                  ZONE        SIZE_GB  TYPE         STATUS
notebook-storage-jdr  us-west1-b  10       pd-standard  READY

New disks are unformatted. You must format and mount a disk before it
can be used. You can find instructions on how to do this at:

https://cloud.google.com/compute/docs/disks/add-persistent-disk#formatting
```