# IoT

English | [Français](README.fr.md)

Inception-of-Things: Kubernetes setups with K3s on Vagrant virtual machines, then with k3d, GitLab and Argo CD.

## Context

This is a project from the 42 curriculum, done in a team. It consists of Vagrantfiles, shell scripts and Kubernetes manifests, with one directory per part.

## How it works

1. `p1` creates two Debian virtual machines: a K3s server at `192.168.56.110` and a K3s agent at `192.168.56.111`. The server copies its join token to `/vagrant/node-token`. The agent script waits for that file for up to three minutes, then joins the cluster.
2. `p2` creates one virtual machine with a K3s server and deploys three `traefik/whoami` applications, with 1, 3 and 1 replicas. A Traefik Ingress routes by host name: `app1.com` to the first, `app2.com` to the second, any other host to the third.
3. `p3` needs no virtual machine. A script installs Docker, k3d and kubectl, creates a k3d cluster with one agent, and deploys the `rmarcas42/playground:v1` image in the `dev` namespace.
4. `bonus` is a script that creates another k3d cluster and installs Argo CD and GitLab with Helm. An Argo CD `Application` manifest points to a repository hosted in that GitLab and synchronizes it into the `dev` namespace, with pruning and self-healing.

## Dependencies

For `p1` and `p2`:

- Vagrant
- VirtualBox
- Network access
- 1 CPU and 1024 MB of memory per virtual machine (two machines for `p1`, one for `p2`)

For `p3` and `bonus`:

- A Debian-based Linux on x86-64 with `apt-get` and `systemd`
- Root access (`sudo`)
- `curl`
- Network access

## Build and usage

There is nothing to compile. `p1` and `p2` use the same server name and IP address, so destroy one with `vagrant destroy -f` before starting the other.

### Part 1

Create both machines, then list the two nodes from the server:

```sh
cd p1
vagrant up
vagrant ssh server -c "kubectl get nodes -o wide"
```

### Part 2

Create the machine and list what was deployed:

```sh
cd p2
vagrant up
vagrant ssh -c "kubectl get all && kubectl get ingress"
```

From the host, the `Host` header selects the application. The last request has no matching host and reaches the third one.

```sh
curl -H "Host: app1.com" http://192.168.56.110
curl -H "Host: app2.com" http://192.168.56.110
curl http://192.168.56.110
```

### Part 3

Run the script from `p3`, because it reads the manifests from `confs/`. The file is committed with CRLF line endings, so the command removes them on the fly and leaves the file unchanged:

```sh
cd p3
bash <(tr -d '\r' < scripts/install.sh)
```

The script adds your user to the `docker` group, which takes effect at the next login. On the first run, log out and back in, then run it again.

The Ingress serves the application on port 80 of the cluster, which is published on port 8080 of the host:

```sh
kubectl get all -n dev
curl http://localhost:8080
```

### Bonus

The script reads its Helm values from `/vagrant/confs/`, and the repository has no Vagrantfile for this part. Run it on a machine where the `bonus` directory is available as `/vagrant`:

```sh
sudo bash /vagrant/scripts/install-gitlab.sh
```

The script does not create the GitLab repository or register the Argo CD application. Create the `rmarcas/playground` repository in GitLab with the application manifests on its `main` branch, then apply:

```sh
sudo kubectl apply -f /vagrant/confs/argocd-gitlab-app.yaml
```
