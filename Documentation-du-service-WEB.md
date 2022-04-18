# Organisation des configurations 

Les fichiers de configuration du service WEB se trouvent ici (lien vers le répertoire github correspondant). 

Ils sont organisés de la manière suivante : # Organisation des configurations 

Les fichiers de configuration du service WEB se trouvent ici [https://github.com/CardinPatson/SysAdmin/tree/master/web](https://github.com/CardinPatson/SysAdmin/tree/master/web) 

Ils sont organisés de la manière suivante : 

![image](https://user-images.githubusercontent.com/71373221/163648900-cf01fb77-6117-429b-b2bd-0a9bc72cb175.png)


- Les utilisateurs de la DB sont définis dans le fichier .env
- Le script de création des tables et insertion des données est dans le fichier schema.sql
- La configuration des images est dans le fichier docker-compose.yml
- Le service nginx est configuré dans le fichier default.conf. 
Ce fichier permet de mettre en place les différents sites web, les ports d'écoutes, les logs des serveurs ainsi que les paramètres de sécurité.
- La page web pour les clients est index.html
- La page web pour les revendeurs est index.php

# Maintenance

## Procédure pour mettre à jour les images:

1. Choisir dans docker-compose.yml les versions requises (dockerfile pour PHP)

2. Démarrer les containers à l'aide de l'option --build permet recréer les images: 

`docker-compose up -d --build`

## Procédure pour mettre à jour Nginx:

1. Faire un backup de la config

`$ sudo cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.backup`

2. Installer les dépendances

`$ sudo apt-get install software-properties-common python-software-properties`

3. Ajouter le référentiel pour la version stable de Nginx

`$ sudo add-apt-repository ppa:nginx/stable`

4. Maintenant on upgrade

`$ sudo apt-get update`

5. On installe Nginx

`$ sudo apt-get install nginx`


## Procédure en cas d'ajout d'une nouvelle page web

Copier les fichiers des nouvelles pages web dans l'un des répertoires ci-dessous puis redémarrer le container Nginx

`volumes:`

                `- ./b2b:/srv/www/api`
                `- ./www:/srv/www/client`



# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

- Logs : Fichiers /X/Y/logs.log
- Procédure de test 1 : Taper la commande "...." pour tester la joignabilité du service.  Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.  
- Procédure de test 2 : Taper la commande "...." pour tester si le service répond XX à une requête YY.  Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.  

## Erreurs fréquentes

- Oubli de la configuration des ports UDP => le service n'est pas joignable
- Permissions incorrectes sur le fichier XXX  => La page demandée ne s'affiche pas
- ... 





