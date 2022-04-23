# Organisation des configurations 

Les fichiers de configuration du service mail se trouvent [ici](https://github.com/CardinPatson/SysAdmin/tree/master/mail). 

Ils sont organisés de la manière suivante : 

- La DB qui contient : 
     - le fichier db.sql

       C'est à partir de ce fichier que l'on va créer la base de données qui contiendra le nom de domaine ainsi que les données des futurs utilisateurs telles que leur nom d'utilisateur et leur adresse mail

     - le fichier users.sql
       
       ......................................


- Le service postfix, responsable de l'envoi des mails suivant le protocole SMTP. Il est composé des fichiers suivants : 
     - main.cf

     - master.cf

     - virtual-domain.cf

     - virtual-email2email.cf

     - virtual-forwardings.cf

     - virtual-users.cf

- Le service dovecot, responsable de la récupération des mails suivant le protocole iMAP. Il est composé des fichiers suivants : 
     - conf.d

     - dovecot-sql.conf.ext

     - dovecot.conf

- Le répertoire dkim-dmarc, responsable de l'ajout d'une signature cryptographique pour tous les courriers sortant (dkim) ainsi que de l'annonce des
 mécanismes utilisés pour l'authentification (dmarc). Il contient 4 fichiers : 

     - KeyTable

     - SigningTable

     - TrustedHosts

     - opendkim.conf

- Le répertoire spamassassin, qui va permettre de filtrer le trafic des mails. On y retrouve les fichiers suivants : 


# Maintenance

## Mise à jour des services

- postfix

Pour mettre à jour postfix, il faut exécuter les commandes suivantes : 

> $ sudo apt update                                   # mise à jour du package index

> $ sudo apt install -y postfix postfix-mysql         # mise à jour du package postfix-mysql

- dovecot

Pour mettre à jour dovecot, il faut exécuter les commandes suivantes :

> $ sudo apt update                                                  # mise à jour du package index

> $ sudo apt install -y dovecot-core dovecot-imapd dovecot-mysql     # mise à jour des packages : dovecot, iMAP daemon et dovecot-mysql

- base de données

Pour mettre à jour la base de données, il faut exécuter les commandes suivantes : 

> $ sudo apt update                                                  # mise à jour du package index

> $ sudo apt install mysql-server                                    # mise à jour du package mysql-server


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

En fonction des différents services, on peut utiliser les commandes suivantes :  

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





