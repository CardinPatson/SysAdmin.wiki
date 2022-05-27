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

Télécharger la dernière version d'Asterisk puis la décompresser:

```
cd /usr/src
wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-19-current.tar.gz
tar -zxvf asterisk-19-current.tar.gz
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

Choisir un numéro de téléphone puis ajouter une entrée comme ci-dessous dans user.conf, 
```
[400]
type=peer
fullname = Service Comptabilite 
username = servicecomptabilite
secret = password
context = Compta
```

Ajouter le routage nécessaire dans extensions.conf:

```
[Compta]

exten => 200,1,Answer()
exten => 200,n,Queue(Compta_q)
exten => 200,n,Voicemail(${EXTEN}@Compta_vm)
exten => 200,n,Hangup()

exten => _2[0-8]X,1,Dial(SIP/${EXTEN},40)
exten => _2[0-8]X,2,Voicemail(${EXTEN}@Compta_vm)

exten => 299,1,Answer()
exten => 299,2,VoiceMailMain(${CALLERID(num)}@Compta_vm)

exten => _4XX,1,Goto(Direction,401,1)
exten => _1XX,1,Goto(Ouvrier,${EXTEN},1)
exten => _3XX,1,Goto(Commercial,${EXTEN},1)

```
Ajouter la configuration de la boite vocale dans voicemail.conf comme ci-dessous:

```
[comptablesvm]
250 => [mdp], comptapostecommun
251 => [mdp], comptabiliteposte1
252 => [mdp], comptabiliteposte2
```

Il faut relancer le service asterisk pour que les changements soient pris en compte, utiliser les commandes ci-dessous:

```
asterisk –rv
reload
```

## Procédure en cas de départ d'un employé

Supprimer les du numéro de l'employé du fichier user.conf

Supprimer les lignes de configuration de extensions.conf

Supprimer la configuration de la boite vocale de voicemail.conf

Il faut relancer le service asterisk pour que les changements soient pris en compte, utiliser les commandes ci-dessous:

```
asterisk –rv
reload
```
# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

- Logs : Les logs d'Asterisk se trouvent dans le répertoire /var/log/asterisk. Il existe une variété de différents types de fichiers journaux, généralement un fichier remontant à un certain nombre de jours.

- Démarrer Asterisk dans un mode console. Dans ce mode, Asterisk ne s’exécute pas en tant que service ou démon d’arrière-plan, mais s’exécute directement dans la console, ce qui permet de voir les erreurs en temps réel. Utiliser la commande suivante:

`# asterisk -vvvc`

- Pour rester connecté à la console, afin d'exécuter des commandes, utiliser la commande suivante:

`# asterisk -r`

- Pour avoir des logs en mode verbose il faut ajouter des v:

`# asterisk -rvvvvvvvv`

- Verifier l'etat du service asterisk

`# service asterisk status` 

## Erreurs fréquentes

- Le problème le plus courant rencontré est l’échec de se connecter au service Asterisk s’exécutant en arrière-plan. Il vaut le démarrer en mode console pour trouver la cause de ce problème. 





