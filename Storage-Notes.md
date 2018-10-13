## Notes on durable notebook storage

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


