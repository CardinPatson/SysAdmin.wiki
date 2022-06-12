Conteneurisation du service

# Utilisation de Docker pour le service
Comme pour les autres services, nous avons utilisé un conteneur Docker. L'avantage d'un conteneur Docker est qu'il possède son propre environnement d'exécution et donc ses propres répertoires. À noter qu'il faut être en ROOT pour utiliser Docker. Chaque conteneur est créé à partir d'une image, créée elle-même à partir d'instructions listées dans un Dockerfile. Grâce à docker-compose, un fichier écrit au format yml, il est possible de lister l'ensemble des conteneurs à déployer.

# Le Dockerfile
Le Dockerfile est un fichier où chaque ligne est une instruction :

- FROM : première ligne obligatoire, c'est l'image sur laquelle on se base.
- RUN : spécifie une commande à exécuter lors du build de l'image.
- COPY : copie les fichiers qu'on veut utiliser.
- CMD : spécifie une commande qui sera exécutée lors du lancement du conteneur.
- ENV : définit les variables d'environnement.
- WORKDIR : permet de changer de répertoire.
- EXPOSE : permet d'exposer un port vers l'extérieur du conteneur.
- ...

[Dockerfile resolver](https://github.com/CardinPatson/SysAdmin/blob/master/services_internes/resolver/Dockerfile)

[Dockerfile SOA interne](https://github.com/CardinPatson/SysAdmin/blob/master/services_internes/SOA_interne/Dockerfile)

[Dockerfile intranet](https://github.com/CardinPatson/SysAdmin/blob/master/services_internes/intranet/Dockerfile)

[Dockerfile Samba](https://github.com/CardinPatson/SysAdmin/blob/master/services_internes/samba/Dockerfile)

### Obtenir une image
On peut récupérer une image via le DockerHub qui est un répertoire en ligne qui met à disposition des millions d'images Docker.

`docker pull <nom_image>`

On peut également récupérer une image en compilant un Dockerfile avec la commande suivante

`docker build -t <nom_image>`

### Liste des images installées
`docker images`

### Supprimer une image
`docker rmi <id_image>`

# Le conteneur
### Démarrer un conteneur
`docker run -dp 53:53 --name <nom_image>` permet de créer et de démarrer le conteneur à partir de l'image

### Liste des conteneurs Docker lancés
`docker ps docker ps -a` affiche la liste de tous les conteneurs même ceux éteints.

### Exécuter une commande dans un conteneur
`docker exec -it <nom_conteneur> <nom_commande>`

### Arrêter un conteneur
`docker stop <id_conteneur>`

### Redémarrer un conteneur
`docker restart <id_conteneur>`

### Supprimer un conteneur
`docker rm <id_conteneur>`


Sources
https://www.axopen.com/blog/2021/03/docker-presentation-concepts-cles/

https://www.axopen.com/blog/2021/03/docker-tuto-deployer-conteneurs/

https://www.youtube.com/watch?v=fqMOX6JJhGo

https://docs.docker.com/compose/

https://gabrieltanner.org/blog/docker-compose/