# Organisation des configurations 

Les fichiers de configuration du service DNS se trouvent [ici](hhttps://github.com/CardinPatson/SysAdmin/tree/master/SOA_externe). 

Ils sont organisés de la manière suivante : 

- [named.conf](https://github.com/CardinPatson/SysAdmin/blob/master/SOA_externe/named.conf) qui reprend la configuration principale avec les options de bind et les différentes zones où les requêtes seront redirigées.
- [db.m1-3.ephec-ti.be](https://github.com/CardinPatson/SysAdmin/blob/master/SOA_externe/exemple_zone.ephec-ti.be) Le fichier de configuration de la zone m1-3.ephec-ti.be

# Maintenance

## Procédure pour mettre à jour le(s) logiciel(s) serveur

<Liste des commandes avec explication de chaque étape>

- sudo apt update && apt upgrade 

## Procédure en cas d'ajout d'un nouvel utilisateur

<Liste des commandes avec explication de chaque étape>

## Procédure en cas de départ d'un employé

<Liste des commandes avec explication de chaque étape>

## Procédure en cas d'ajout d'une nouvelle page web

<Liste des commandes avec explication de chaque étape>

# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

- Logs : Fichiers /var/log/named/misc.log
- Procédure de test 1 : Taper la commande "...." pour tester la joignabilité du service.  Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.  
- Procédure de test 2 : Taper la commande "...." pour tester si le service répond XX à une requête YY.  Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.  

## Erreurs fréquentes

- Oubli de la configuration des ports UDP => le service n'est pas joignable
- Permissions incorrectes sur le fichier XXX  => La page demandée ne s'affiche pas
- ... 





