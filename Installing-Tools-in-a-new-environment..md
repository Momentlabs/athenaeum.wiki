# Installing a development environment on a Mac

## Gcloud
This is described here: [https://cloud.google.com/sdk/docs/quickstart-macos](https://cloud.google.com/sdk/docs/quickstart-macos)

Gcloud has command completion. Yay! Very helpful.

Some useful gcloud commands

| Command | Description |
| ------- | ----------- |
|gcloud info|Display lots of config information including the current Active Configuration.|
|gcloud config list|Displays just the Active Configuration variables.|
|gcloud config configurations list|Displays the list of preconfigured Configurations.|
|gcloud config configurations create athenaeum-prod|Creates the configuration "named athenaeum-prod" and sets it to a blank and active configuration.|
|gcloud config set project momentlabs-jupyter|sets the cofiguration variable core/project to momentlabs-jupyter.|
|gcloud config --help|Displays a man page for the config command|

## Github
SSH connection to github is required, at least by Terraform, and so ensuring that your github account has an SSH key is required.

This is described here: https:[//help.github.com/en/articles/adding-a-new-ssh-key-to-your-github-account](https://help.github.com/en/articles/adding-a-new-ssh-key-to-your-github-account)

## Homebrew
We'll use Homebrew as a package manager. This is described here: [https://brew.sh/](https://brew.sh/)

## Terraform
Terraform is the cluster provisioning tool. Docs are found at: [https://www.terraform.io/docs/index.html](https://www.terraform.io/docs/index.html)

Terraform requires Github access to get modules from our local repository.

```
brew install terraform
```

## Helm
Helm is the package manager and kuberntes configuration system we use.

The docs are found at [https://helm.sh/docs/](https://helm.sh/docs/).

```
brew install helm
```