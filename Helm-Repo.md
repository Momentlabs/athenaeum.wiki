## Overview

We're keeping our own Helm repo to provide access to the Chart(s) for deployment. 
This document describes the pieces and procedures.

A helm repo is really just a collection of gzipped tar files with an index.yaml file that has meta-data about the files: version, dates, description etc.

Any web server can serve these up. After fooling around with just using github for this, we ended up hosting in a Google Cloud Storage bucket. The updates with GCP Cloud Build, but updates could just easily happen via the command line.

The basics for updating and using a Helm repo are:

1. Create a package of the chart version you want. `helm package`
2. Get the current index file from the target Helm repo.
3. Update the current index with the new chart - merging the new chart/version in. `helm repo index --merge`
4. Put the new index and the chart into the repo (web server).
5. Tell helm about your repo (which it remembers) so you can use it. `helm repo add`

We are going to run two repos, a staging repo and a production repo. For convenience we will name them the same except the suffixes will be the name of the relevant git branch: staging = staging, production = master.

Here are the repo buckets:

Bucket                       | Environment    | Git Branch |
-----------------------------|----------------|------------|
gs://momentlabs-helm-master  | Production     | master     |
gs://momentlabs-helm-staging | Staging        | staging    |

The update process is:

1. Copy the repo index file from the repo to the local file system.
2. Run `helm package` to create the chart artifact. It's a .tgz file.
3. Run `helm index --merge index.yaml .` to merge the current (possibly set) of .tgz files into the index.
4. Put the *.tgx file and the index.yaml file up into the bucket.

Here is a `cloudbuild.yaml` file that does this. 

```yaml
steps:
- name: 'gcr.io/cloud-builders/gsutil'
  args: ['cp', '$_GS_HELM_REPO_BUCKET_HEAD-$BRANCH_NAME/index.yaml', '.']
  env: 
  - 'BUILD_NAME=${_BUILD_NAME}'
  - 'BRANCH_NAME=${BRANCH_NAME}'
  - 'REPO_NAME=${REPO_NAME}'
  - 'BUILD_DESCRIPTION=Push athenaeum helm chart package to helm repo $_GS_HELM_REPO_BUCKET_HEAD-$BRANCH_NAME'
- name: 'devth/helm'
  args: [ 'helm', 'package', '--save=false', 'athenaeum']
- name: 'devth/helm'
  args: [ 'helm', 'repo', 'index', '--debug', '--merge', 'index.yaml', '.' ]
- name: 'gcr.io/cloud-builders/gsutil'
  args: [  'cp', 'index.yaml', '*.tgz', '$_GS_HELM_REPO_BUCKET_HEAD-$BRANCH_NAME' ]
substitutions:
  _BUILD_NAME: 'Athenaeum Chart Helm Repo Update'
  _GS_HELM_REPO_BUCKET_HEAD: 'gs://momentlabs-helm'
```
The command line equivalent for staging, assuming you're in the root of the athenaeum repo is:

```bash
$ gsutil cp gs://momentlabs/helm-staging/index.yaml .
$ helm package atheneaeum
$ helm repo index --merge index.yaml .
$ gsutil cp *.tgz index.yaml gs://momentlabs-helm-staging
```

The `--save=false` in the cloudbuild case of `helm package` is to keep from saving a local copy in a home helm directory that doesn't exist on the build server.

### To use the repo
Add the repos to helms repo list.

```bash
$ helm repo add athenaeum-prod gs://momentlabs-helm-master
$ helm repo add athenaeum-staging gs://momentlabs-helm-staging
```

Then you can search for the athenaeum chart:

```bash
$ helm search athenaeum
NAME                       	CHART VERSION	APP VERSION	DESCRIPTION
athenaeum-prod/athenaeum   	0.0.3        	1.0        	Athenaeum core platform
athenaeum-staging/athenaeum	0.0.3        	1.0        	Athenaeum core platform
local/athenaeum            	0.0.3        	1.0        	Athenaeum core platform
```

### Build automation

GCP Builds has been set up to automatically update the repo when a push is done to the relevant files in the github account. So a push to master will update the production repo, a push to staging will update the staging repo.





