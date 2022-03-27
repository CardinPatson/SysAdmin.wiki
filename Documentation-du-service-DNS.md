# Organisation des configurations 

Les fichiers de configuration du service DNS se trouvent [ici](hhttps://github.com/CardinPatson/SysAdmin/tree/master/SOA_externe). 

Ils sont organisés de la manière suivante : 

- [named.conf](https://github.com/CardinPatson/SysAdmin/blob/master/SOA_externe/named.conf) qui reprend la configuration principale avec les options de bind et les différentes zones où les requêtes seront redirigées.
- [db.m1-3.ephec-ti.be](https://github.com/CardinPatson/SysAdmin/blob/master/SOA_externe/exemple_zone.ephec-ti.be) Le fichier de configuration de la zone m1-3.ephec-ti.be

# Maintenance

## Procédure pour mettre à jour le(s) logiciel(s) serveur

Pour mettre à niveau vers des versions plus récentes :

1.Téléchargez l'image Docker mise à jour :

`docker pull bind9`


2.Arrêtez l'image en cours d'exécution :

`docker stop bind`

3.Retirer le conteneur arrêté

`docker rm -v bind`

et

`rm -rf .bind9`

4.Démarrer l'image mise à jour

`docker run -name bind -d \`
  `[OPTIONS] \`
  `bind9`


## Procédure d'ajout d'un nouveau Serveur

Se connecter avec un shell interactif :

`docker exec -it bind9-container /bin/bash`

Ajouter les RR dans db.m1-3.ephec-ti.be

`[NOM DU SERVEUR]  IN  [TYPE D'ADRESSE]  [ADRESSE IP]`

Exemple:

`www             A       172.96.231.201   ; Changer le nom et l'@IP`

## Procédure de suppression d'un serveur

Se connecter avec un shell interactif :

`docker exec -it bind9-container /bin/bash`

Supprimer les RR de db.m1-3.ephec-ti.be

`www             A       172.96.231.201  `

# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

Pour déboguer le conteneur :

`docker logs -f bind9-container`

Pour obtenir un shell interactif :

`docker exec -it bind9-container /bin/bash`

- Logs : Fichiers /var/log/named/misc.log
- Procédure de test 1 : Taper la commande `dig m1-3.ephec-ti.be` pour tester la joignabilité du NS.  Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.  
- Procédure de test 2 : Taper la commande "...." pour tester si le service répond XX à une requête YY.  Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.  

## Erreurs fréquentes

1- Oubli de rendre le service bind9 accessible en ligne. Pour résoudre ce problème il suffit d'ajouter la ligne suivante dans le fichier named.conf.options :

`listen-on port 53 { any; };`





