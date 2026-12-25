# IoT

[English](README.md) | Français

Inception-of-Things : des installations Kubernetes avec K3s sur des machines virtuelles Vagrant, puis avec k3d, GitLab et Argo CD.

## Contexte

C'est un projet du cursus 42, réalisé en équipe. Il se compose de Vagrantfiles, de scripts shell et de manifestes Kubernetes, avec un répertoire par partie.

## Fonctionnement

1. `p1` crée deux machines virtuelles Debian : un serveur K3s en `192.168.56.110` et un agent K3s en `192.168.56.111`. Le serveur copie son jeton d'adhésion dans `/vagrant/node-token`. Le script de l'agent attend ce fichier pendant trois minutes au maximum, puis rejoint le cluster.
2. `p2` crée une machine virtuelle avec un serveur K3s et déploie trois applications `traefik/whoami`, avec 1, 3 et 1 réplicas. Un Ingress Traefik route selon le nom d'hôte : `app1.com` vers la première, `app2.com` vers la deuxième, tout autre hôte vers la troisième.
3. `p3` n'utilise pas de machine virtuelle. Un script installe Docker, k3d et kubectl, crée un cluster k3d avec un agent, et déploie l'image `rmarcas42/playground:v1` dans le namespace `dev`.
4. `bonus` est un script qui crée un autre cluster k3d et installe Argo CD et GitLab avec Helm. Un manifeste `Application` d'Argo CD pointe vers un dépôt hébergé dans ce GitLab et le synchronise dans le namespace `dev`, avec suppression des ressources retirées et correction des dérives.

## Dépendances

Pour `p1` et `p2` :

- Vagrant
- VirtualBox
- Un accès réseau
- 1 CPU et 1024 Mo de mémoire par machine virtuelle (deux machines pour `p1`, une pour `p2`)

Pour `p3` et `bonus` :

- Une distribution Linux basée sur Debian, en x86-64, avec `apt-get` et `systemd`
- Un accès root (`sudo`)
- `curl`
- Un accès réseau

## Compilation et utilisation

Il n'y a rien à compiler. `p1` et `p2` utilisent le même nom de serveur et la même adresse IP : détruisez les machines de l'une avec `vagrant destroy -f` avant de démarrer l'autre.

### Partie 1

Créer les deux machines, puis lister les deux nœuds depuis le serveur :

```sh
cd p1
vagrant up
vagrant ssh server -c "kubectl get nodes -o wide"
```

### Partie 2

Créer la machine et lister ce qui a été déployé :

```sh
cd p2
vagrant up
vagrant ssh -c "kubectl get all && kubectl get ingress"
```

Depuis l'hôte, l'en-tête `Host` choisit l'application. La dernière requête ne correspond à aucun nom d'hôte et atteint la troisième.

```sh
curl -H "Host: app1.com" http://192.168.56.110
curl -H "Host: app2.com" http://192.168.56.110
curl http://192.168.56.110
```

### Partie 3

Lancer le script depuis `p3`, car il lit les manifestes dans `confs/`. Le fichier est versionné avec des fins de ligne CRLF : la commande les retire à la volée et laisse le fichier inchangé.

```sh
cd p3
bash <(tr -d '\r' < scripts/install.sh)
```

Le script ajoute votre utilisateur au groupe `docker`, ce qui prend effet à la prochaine connexion. Au premier lancement, déconnectez-vous puis reconnectez-vous, et relancez-le.

L'Ingress sert l'application sur le port 80 du cluster, publié sur le port 8080 de l'hôte :

```sh
kubectl get all -n dev
curl http://localhost:8080
```

### Bonus

Le script lit ses valeurs Helm dans `/vagrant/confs/`, et le dépôt n'a pas de Vagrantfile pour cette partie. Lancez-le sur une machine où le répertoire `bonus` est accessible sous `/vagrant` :

```sh
sudo bash /vagrant/scripts/install-gitlab.sh
```

Le script ne crée pas le dépôt GitLab et n'enregistre pas l'application Argo CD. Créez le dépôt `rmarcas/playground` dans GitLab avec les manifestes de l'application sur sa branche `main`, puis appliquez :

```sh
sudo kubectl apply -f /vagrant/confs/argocd-gitlab-app.yaml
```
