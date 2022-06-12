# Utilisation de Docker pour le service
Nous avons utilisé docker dans le cadre de la configuration du service mail afin de simuler un environnement d'éxécution pour les services postfix, dovecot, mysql, spamassassin. Le conteneur sera crée à partir d'une image docker qui suivra les instructions listées dans le [dockerfile](https://github.com/CardinPatson/SysAdmin/blob/master/mail/Dockerfile)
Grâce à [docker-compose](https://github.com/CardinPatson/SysAdmin/blob/master/mail/docker-compose.yml), on va construire notre conteneur plus facilement avec la commande `docker-compose up`.

# Dockerfile

Dans le Dockerfile du mail on a les instructions suivantes


| Commande | Exemple | Explication |
|-----------|----------|-------------
FROM |  FROM ubuntu:latest   | Permet de récupérer l'image d'ubuntu sur le docker hub | 
RUN  |  RUN apt install nano mutt telnet mailutils bsd-mailx net-tools -y  |  Permet d'installer les outils ou paquets qui vont nous permettre de configurer notre conteneur | 
COPY | COPY postfix/main.cf /etc/postfix/main.cf | Permet de copier des fichiers de configuration de la machine hôte dans le conteneur docker |
WORKDIR | WORDIR /etc | Permet de définir le répertoire de travail du conteneur (la où on doit démarrer lors de l'entrée dans le conteneur) | 
CMD  | CMD [ "sh" ,"-c" , "service start postfix;dovecot;opendkim;msql" ] | Permet de spécifier une commande qui sera exécutée lors du lancement du conteneur |  


# Gestion d'image Docker

#### Création d'image Docker
On peut créer une image à partir du Dockerfile avec la commande suivante

```
docker build -t mail_image ./path/to/Dockerfile
```

## Liste des images installées
```
docker images
```

## Supprimer une image
```
docker rmi <id_image>
```

# Le conteneur

## Création du conteneur mail à partir de l'image
```
docker run -d -p 25:25/tcp -p 110:110/tcp -p 143:143/tcp -p 465:465/tcp -p 587:587/tcp -p 993:993/tcp -p 995:995/tcp --name mail_container2 mail_image`
``` 
- permet de créer et de démarrer le conteneur à partir de l'image 
- Ouvre les port nécessaire au fonctionnement du service mail

### Liste des conteneurs Docker lancés

```
docker ps

docker ps -a affiche la liste de tous les conteneurs même ceux éteints.
```
### Exécuter un conteneur

```
docker exec -it mail_container_2 /bin/bash
```

## Arrêter un conteneur
```
docker stop mail_container_2
```

## Redémarrer un conteneur
```
docker restart mail_container_2
```

## Supprimer un conteneur
```
docker rm mail_container_2
```

## Sources
https://www.axopen.com/blog/2021/03/docker-presentation-concepts-cles/

https://www.axopen.com/blog/2021/03/docker-tuto-deployer-conteneurs/

https://www.youtube.com/watch?v=fqMOX6JJhGo

https://docs.docker.com/compose/