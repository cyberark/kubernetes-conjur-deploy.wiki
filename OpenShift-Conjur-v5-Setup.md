# Cluster Setup

_Assumes that you are using a working OpenShift Origin cluster v3.9_

## DNS name use

If you used an unresolvable DNS name, make sure that you can access the server using that DNS name
```
echo "<ip-of-master-oc> <dns-name>" | sudo tee -a /etc/hosts
```

# Permission setup

We will need 3 accounts set up:
1. Cluster super administrator
1. Namespace administrator
1. Local developer

# Deploying the cluster

## Access to the built-in registry

If this is a completely new cluster, you will need to make a few changes to have the Docker Registry accessible over https. Since we won't be creating valid SSL certificates, we will need to make our local machine be accessible over an insecure connection from the local daemon.

Edit your version of `daemon.json` for your OS. On an Linux and OSX machine this is in `/etc/docker/daemon.json` (on OSX you can also do it in the UI under `Preferences -> Daemon -> Basic -> Insecure Registries`). If your DNS name is `foo.bar.local`, and you're adding this change directly to the file, this change in JSON is needed:
```json
{
        "insecure-registries": [
                "foo.bar.local"
        ]
}
```

You *must* restart your Docker daemon after this change either using the UI on OSX or on Linux restarting the service (`sudo systemctl restart docker`).

## Testing the registry access

To test that your registry is working properly, you can try logging in. In this example, our DNS name is `foo.bar.local`.
```
docker login foo.bar.local
Username:
Password:
...
```
