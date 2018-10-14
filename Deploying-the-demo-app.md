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

TODO: Remove this section if the PRs get merged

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
export TEST_APP_NAMESPACE_NAME=test-app #for project/namespace in OC

# Below must match what was used in the deploy step
export CONJUR_NAMESPACE_NAME=<conjur-namespace-name>
export DOCKER_REGISTRY_URL=<registry-domain>
export DOCKER_REGISTRY_PATH=<registry-domain>/<additional-pathing>
export CONJUR_ACCOUNT=<account-name>
export CONJUR_ADMIN_PASSWORD=<admin-password>
export AUTHENTICATOR_ID=<service-id>
```
- Source that file into your shell
```
source cluster.env
```

As with the deployment step there are a series of scripts in the root of the repository numbered 0-7, each performs a step as described in the filename. The file `start` runs each in series to deploy the test app from start to finish. When complete, it will have created a small app (TODO: description of the app here). Finally it will print out a demonstration of secrets used in the app retrieved from Conjur.

- Manual scripts run
  - End of script 1 might not work but not a blocker
- The init flow does not work and can be skipped by commenting out the call to `deploy_init_container_app` in script 6 of the demo (you may also want to comment out the init validation in script 7)

## Verify that it works
* What would go here, since the last step prints the proof?
TODO