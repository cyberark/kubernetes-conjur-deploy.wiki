# Fetching the repository

Ensure that you have `git` installed and fetch the repository:
```
$ git clone https://github.com/cyberark/kubernetes-conjur-deploy
Cloning into 'kubernetes-conjur-deploy'...
remote: Enumerating objects: 100, done.
remote: Counting objects: 100% (100/100), done.
remote: Compressing objects: 100% (70/70), done.
remote: Total 325 (delta 56), reused 39 (delta 30), pack-reused 225
Receiving objects: 100% (325/325), 73.18 KiB | 2.29 MiB/s, done.
Resolving deltas: 100% (191/191), done.

$ cd kubernetes-conjur-deploy

[kubernetes-conjur-deploy] $
```

# Deploy the Conjur cluster

Prepare your terminal environment as described in the [kubernetes-conjur-deploy README.md](https://github.com/cyberark/kubernetes-conjur-deploy#setup). An example is below.

```
export CONJUR_VERSION=5
export PLATFORM=openshift
export OSHIFT_CLUSTER_ADMIN_USERNAME=superadmin
export OSHIFT_CONJUR_ADMIN_USERNAME=developer
export DOCKER_REGISTRY_PATH=registry.foo.bar.local
export CONJUR_NAMESPACE_NAME=conjur-cluster
export CONJUR_APPLIANCE_IMAGE=your-registry.local/conjur-appliance:5.2.1
export CONJUR_ACCOUNT=my-org-name
export CONJUR_ADMIN_PASSWORD=SpecialSecret123
export AUTHENTICATOR_ID=anything-I-like
```

There are a series of scripts in the root of the repository numbered 0-8, each performs a step as described in the filename. The file `start` runs each in series to deploy the cluster from start to finish. When complete, it will have created a Conjur cluster comprised of one master, two standbys, and two followers. Finally it will print out the necessary info for interacting with Conjur.

# Verifying that the cluster is deployed

* Visit the namespace in the UI and ensure there are no errors
* Login to the cluster via CLI
* Set up access to the web UI via hosts file (see [Using the Conjur UI](https://github.com/cyberark/kubernetes-conjur-deploy/wiki/Using-the-Conjur-UI))
* RSH/exec into the CLI pod and try it out

TODO: Needs more ideas and instructions.