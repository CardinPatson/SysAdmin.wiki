# Organisation des configurations 

Les fichiers de configuration du service mail se trouvent [ici](https://github.com/CardinPatson/SysAdmin/tree/master/mail). 

Ils sont organisés de la manière suivante : 

- La DB qui contient : 
     - le fichier db.sql

       C'est à partir de ce fichier que l'on va créer la base de données qui contiendra le nom de domaine ainsi que les données des futurs utilisateurs telles que leur nom d'utilisateur et leur adresse mail

     - le fichier
- Le service principal est configuré dans le fichier yyy.cfg
- ... 
- ... 

# Maintenance

## Procédure pour mettre à jour le(s) logiciel(s) serveur

<Liste des commandes avec explication de chaque étape>

## Procédure en cas d'ajout d'un nouvel utilisateur

<Liste des commandes avec explication de chaque étape>

## Procédure en cas de départ d'un employé

<Liste des commandes avec explication de chaque étape>

## Procédure en cas d'ajout d'une nouvelle page web

<Liste des commandes avec explication de chaque étape>

# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement du service mail, le premier réflexe est d'aller consulter le fichier des logs dans le dossier **/var/log**

Quelques commandes pour collecter des informations : 

* Vérifier le status
> service <nameservice> status
* Vérifier si le sous-domaine existe
> dig smtp.m1-3.ephec-ti.be  (__pour posfix__)
> dig imap.m1-3.ephec-ti.be  (__pour dovecot__)
* Vérifier les connexions SMTP (port 25)
> netstat -ant | grep 25
* Vérifier les options de configuration de Dovecot
> dovecot -a
> dovecot -n __(si modifications par rapport aux valeurs par défaut)__
* Vérifier la liste d'attente
> #mailq

## Erreurs fréquentes

##### La connexion Internet limite certains ports
##### Le firewall bloque le service mail
##### L'authentification pour l'envoi est désactivée
##### 





