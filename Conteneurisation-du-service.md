# Utilisation de Docker pour le service
Comme pour les autres services, nous avons utilisé un conteneur Docker. L'avantage d'un conteneur Docker est qu'il possède son propre environnement d'exécution et donc ses propres répertoires.
À noter qu'il faut être en ROOT pour utiliser Docker
Chaque conteneur est créé à partir d'une image, créée elle-même à partir d'instructions listées dans un Dockerfile

#Obtenir une image
On peut récupérer une image via le DockerHub qui est un répertoire en ligne qui met à disposition des millions d'images Docker.
`docker pull <nom_image>`


### Liste des images installées
`docker images`

# Démarrer un conteneur
`docker run <nom_image>` permet de créer et de démarrer le conteneur à partir de l'image 

### Liste des conteneurs Docker lancés
`docker ps`
`docker ps -a` affiche la liste de tous les conteneurs même ceux éteints.

# Arrêter un conteneur
`docker stop <id_conteneur>`

# Redémarrer un conteneur
`docker restart <id_conteneur>`

# Supprimer un conteneur
`doncker rm <id_conteneur>`

