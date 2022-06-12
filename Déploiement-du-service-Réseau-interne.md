# Le docker-compose
Avantages du docker-compose :

- portabilité : DC permet de créer ou de supprimer un environnement de développement complet avec une seule commande.
- test : permet de reproduire un environnement identique aux circonstances de production.
- plusieurs environnements isolés sur un seul hôte : plusieurs copies sur une seule machine, aucune interférence.

Un fichier docker-compose au format YAML définit la version, les services, les images, les noms, les réseaux, les volumes, les ports, les liens...

On peut détailler certaines propriétés dans la déclaration d'un conteneur au sein d'un docker-compose telles que :

- build : permet de renseigner le Dockerfile à partir duquel on va construire l'image utilisée par le conteneur
- volumes : permet de persister les données grâce à un répertoire virtuel
- container_name : permet de donner un nom au conteneur
- networks : permet d'identifier le réseau sur lequel se connecter
- ports : permet le mappage
- ...

Dans le [Docker-compose des services internes](https://github.com/CardinPatson/SysAdmin/blob/master/services_internes/docker-compose.yml), on peut retrouver la structure du fichier ainsi que les commentaires détaillés.

### Lancer un docker-compose
`docker-compose up`

### Arrêter un docker-compose
`docker-compose down`

Sources : 

