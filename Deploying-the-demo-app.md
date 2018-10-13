# Deploying the demo app

## Fetching the repository

Ensure that you have `git` installed and fetch the repository:
```
$ git clone https://github.com/conjurinc/kubernetes-conjur-demo
Cloning into 'kubernetes-conjur-demo'...
remote: Enumerating objects: 57, done.
remote: Counting objects: 100% (57/57), done.
remote: Compressing objects: 100% (43/43), done.
remote: Total 337 (delta 24), reused 35 (delta 14), pack-reused 280
Receiving objects: 100% (337/337), 3.44 MiB | 5.61 MiB/s, done.
Resolving deltas: 100% (152/152), done.MiB/s, done.
Resolving deltas: 100% (191/191), done.

$ cd kubernetes-conjur-demo

[kubernetes-conjur-demo] $
```

## Using the `geri-special-branch` branch

There are a couple of issues outstanding for master branch of the codebase so you will need the `geri-special-branch` checked out in the repo:
```
$ git checkout geri-special-branch
Branch 'geri-special-branch' set up to track remote branch 'geri-special-branch' from 'origin'.
Switched to a new branch 'geri-special-branch'
```

## Deploy the test app

deploy demo app using `kubernetes-conjur-demo` in `geri-special-branch`
- Add these to a file `cluster.env`
```
export OSHIFT_CLUSTER_ADMIN_USERNAME=superadmin
export OSHIFT_CONJUR_ADMIN_USERNAME=superadmin
export CONJUR_NAMESPACE_NAME=conjur-cluster
export DOCKER_REGISTRY_PATH=<dns-name-of-cluster>
export AUTHENTICATOR_ID=openshift-service-id
export CONJUR_ADMIN_PASSWORD=<conjur-admin-password>
export CONJUR_VERSION=5
export TEST_APP_NAMESPACE_NAME=test-app
export CONJUR_APPLIANCE_IMAGE=registry2.itci.conjur.net/conjur-appliance:5.1.2
export CONJUR_ACCOUNT=conjur-account
export PLATFORM=openshift
```
- Source that file into your shell
```
source cluster.env
```
- Manual scripts run
  - End of script 1 might not work but not a blocker
- The init flow does not work and can be skipped by commenting out the call to `deploy_init_container_app` in script 6 of the demo (you may also want to comment out the init validation in script 7)

## Verify that it works

TODO