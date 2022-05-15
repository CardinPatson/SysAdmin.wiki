# Maintenance du VPS

Explique comment mettre à jour et configurer adéquatement un VPS vierge (ex : mises à jour des packages, installation de Docker, organisation des fichiers, gestion des utilisateurs, …).  

## Connexion via ssh sur une VPS Vierge : 

sur un terminal linux entrer la commande suivante générer des clés ssh sur votre machine et copier votre clé publique sur le VPS: 
```bash 
#Générer vos clés ssh
ssh keygen 
#Copier votre clé sur le vps remplacer user_vps par votre nom d'utilisateur du vps et ip_vps par votre l'ip de votre vps
ssh-copy-id -i ~/.ssh/id_rsa.pub <user_vps>@<ip_vps>
#Connecter vous sur votre vps
ssh <user_vps>@<ip_vps>
```

## Mise à jour du vps
```bash
# Executer les commandes ci-dessous pour mettre à jour votre vps
sudo apt update
sudo apt full-upgrade
```
## Installer et demarrer le service fail2ban 
Pour vous permettre de bloquer les connexions répétées
```bash
sudo apt install fail2ban -y 
#Démarrer le service
service fail2ban start
```

## Installation de docker sur le vps

1. Installer les paquets suivant pour permettre l'utilisation d'un dépôt via https
```bash
 sudo apt-get update
 sudo apt-get install \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
```

2. Ajoutez la clé GPG officielle de Docker
```bash
 curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

3.  configurer le référentiel stable
```bash
 echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

4. Mettez à jour les paquets et installer la derniere version de docker
```bash
 sudo apt-get update
 sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin
```
5. Assurer vous que docker est correctement installé
```bash
docker ps
```

[source](https://docs.docker.com/engine/install/ubuntu/)

## Organisation des fichiers

Pour la configuration d'un service dans un VPS on s'assurera d'avoir dans un dossier représentant le nom du service (par exemple pour le service mail on fera `mkdir ~/mail`) les fichiers de configuration du service mail

Donc pour chaque service à configurer dans un VPS assuser vous d'entrer la commande suivante : 
```bash
#Remplacer <nom_service> par le nom du service à configurer dans le vps
mkdir ~/<nom_service>
```

Tous les services seront configuré avec l'utilisateur root pour eviter des restrictions de permission. Pour utiliser docker sur votre vps vous devez être en mode superutilisateur

A la racine de chaque dossier contenant la configuration d'un service, on retrouvera soit un Dockerfile soit un docker-compose.yml qui va nous permettre à la fin l'édition des fichiers de configuration de notre service de créer le conteneur qui hébergera notre service.

Exemple pour une configuration d'un service mail:
```bash
nano ~/mail
touch  ~/mail/Dockerfile
``` 

# Guide de déploiement 
<!---
Explique comment déployer chaque service sur un VPS vierge (idéalement : une commande docker run ou docker-compose up)
--->
Sur ce [repo](https://github.com/CardinPatson/SysAdmin) vous retrouverer tous les dossiers contenant les fichiers nécessaires à la configuration de chaque service fichiers

## Cloner le repo sur votre vps idéalement dans le repertoire ~
```bash
git clone git@github.com:CardinPatson/SysAdmin.git
``` 
## Déploiement du service SOA Externe

1. Déplacer vous dans le dossier soa_externe du repo et créer l'image nécessaire à la création du conteneur

```bash
cd ~/SysAdmin/SOA_externe
#Remplacer <nom_image> par le nom que vous souhaitez donner à l'image de votre conteneur
docker build -t <nom_image> .
```
2. Créez le conteneur qui permettre de déployer votre service soa externe

```bash
#Remplacer <nom_conteneur> par le nom que vous souhaitez donner à votre conteneur et <nom_image> par le nom de l'image créee précédemment 
docker run -d -p 53:53/tcp -p 53:53/udp --name <nom_conteneur> <nom_image>
```
## Déploiement du service web

1. Déplacer vous dans le dossier contenant les fichier de configuration du service web

```bash
cd ~/SysAdmin/web
```

2. Pour lancer la commande avec docker-compose il est nécessaire d'installer tout d'abord docker-compose sur votre vps : 

- Mettez à jour le référentiel et installer docker-compose
```bash
sudo apt-get update -y
sudo apt-get install docker-compose
docker-compose --version
```
[source](https://linuxhostsupport.com/blog/how-to-install-and-configure-docker-compose-on-ubuntu-20-04/)

- Lancer la création des conteneurs pour le service web

```bash 
docker-compose up
```

## Déploiement du service mail

- Déplacer vous dans le dossier contenant les fichiers de configuration du mail

```bash
cd ~/SysAdmin/mail/
```
- Construisez l'image de votre conteneur

```bash
#Remplacer <nom_image> par le nom que vous souhaitez donner à votre image
docker build -t <nom_image> .
```

- Construisez votre conteneur

```bash
#Remplacez <nom_conteneur> par le nom que vous souhaitez attribuer à votre conteneur et <nom_image> par l'image créer précédemment
docker -d -p 25:25 -p 110:110 -p 465:465 -p 587:587 -p 993:993 --name <nom_conteneur> <nom_image>
```

## Déploiement du service interne

Il est préférable de déploiyer le service interne dans un vps différent de celui ou se trouve le soa externe car celui ci utilisera les mêmes ports : 53
- Clonez le repo dans un autre vps

```bash
git clone git@github.com:CardinPatson/SysAdmin.git
```
- Déplacez vous dans le dossier services_internes

```bash
cd ~/SysAdmin/services_internes
```
- Après avoir installer docker et docker-compose dans celui ci lancer la commande de création des conteneurs

```bash
docker-compose up
```

## Déploiement du service VoIp

- Déplacer vous dans le dossier VoIp
```bash
cd ~/SysAdmin/voip
```

- Lancer la commande de création des conteneurs 

```bash
docker-compose up
```

# Organisation du groupe

Pour ce qui est de la configuration des services, Ils ont été répartie dans les 3 VPS, chacun s'occupant de 2 services à chaque fois 
- Pour les services soa externe et mail 

Ils ont été configuré dans le VPS 176.96.231.203 (Patson). Les deux services se retrouvant dans deux conteneurs différents. Les ports des conteneur étant à chaque fois lié à celui du VPS
 
- Pour le service interne 

Ils ont été configuré dans le VPS 176.96.231.202 (Marina). Afin de tester la configuration du service de partage de fichier il était nécessaire de créer un réseau de conteneur. Vu donc le nombre de conteneur qui étaient requis pour le service interne, il était nécessaire que la configuration du service interne soit dans un conteneur à part pour alléger la charge du VPS.

- Pour le service web et VoIp 

Ils ont été configuré dans le VPS 176.96.231.201 (Ikram)

Pour ce qui est de l'organisation, Il était nécessaire au départ que le soa externe soit accessible afin de pouvoir avancer dans les autres services. Nous avons donc commencer tous ensemble par le soa externe

Lorsqu'il a été terminer chacun s'est lancé dans la configuration des services qui lui a été attribué au départ (dans le [tableau](https://github.com/CardinPatson/SysAdmin/wiki#r%C3%A9partition-des-t%C3%A2ches) reprénant la répartition des tâches ) en se basant sur l'analyse faite avant tout en essayant de comprendre la configuration des autres.



