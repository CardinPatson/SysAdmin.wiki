# Organisation des configurations 

Les fichiers de configuration du service VoIP se trouvent ici: [Lien vers les fichiers de configuration](https://github.com/CardinPatson/SysAdmin/tree/master/VoIP/config). 

Ils sont organisés de la manière suivante : 

#### user.conf : 

Contient la configuration de la liste des utilisateurs. Nous avons utilisé un Template communs qui sera appliqué à tous les utilisateurs, ce qui facilite l'ajout de nouveaux utilisateurs

#### extensions.conf : 
Contient la configuration du Dial Plan qui permet le routage des appels à travers le serveur.
l'exemple ci-dessous illustre le routage des appels vers le directeur 


#### voicemail.conf : 
contient la configuration de la messagerie des utilisateurs pour laisser un message s'ils ne sont pas disponibles:

#### asterisk.conf:

Contient la configuration globale de Asterik:


# Maintenance

## Procédure pour mettre à jour le(s) logiciel(s) serveur

Télécharger la dernière version d'Asterisk

```
cd /usr/src
wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-11-current.tar.gz
tar -zxvf asterisk-11-current.tar.gz
cd asterisk-11.14.1
```

Mise à jour de Asterisk:
```
./configure
make menuselect
make
make install
```
## Procédure en cas d'ajout d'un nouvel utilisateur

<Liste des commandes avec explication de chaque étape>

## Procédure en cas de départ d'un employé

<Liste des commandes avec explication de chaque étape>

## Procédure en cas d'ajout d'une nouvelle page web

<Liste des commandes avec explication de chaque étape>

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





