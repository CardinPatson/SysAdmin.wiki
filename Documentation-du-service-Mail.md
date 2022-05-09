# Organisation des configurations 

Les fichiers de configuration du service mail se trouvent [ici](https://github.com/CardinPatson/SysAdmin/tree/master/mail). 

Ils sont organisés de la manière suivante : 

- La DB qui contient : 
     - le fichier db.sql

       C'est à partir de ce fichier que l'on va créer la base de données qui contiendra le nom de domaine ainsi que les données des futurs utilisateurs telles que leur nom d'utilisateur et leur adresse mail

     - le fichier users.sql
       
       Ce fichier permet d'insérer des adresses mails dans la base de données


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

- local.cf

- spamassassin


# Maintenance

## Mise à jour des services

1. Dans un premier temps, mise à jour du conteneur : 

`$ sudo apt update`                                                  

2. Pour mettre à jour postfix, il faut exécuter les commandes suivantes : 
 
* mise à jour du package postfix-mysql

`$ sudo apt update -y postfix postfix-mysql`        

3. Pour mettre à jour dovecot, il faut exécuter les commandes suivantes : 

* mise à jour des packages : dovecot, iMAP daemon et dovecot-mysql

`$ sudo apt update -y dovecot-core dovecot-imapd dovecot-mysql`     

4. Pour mettre à jour la base de données, il faut exécuter les commandes suivantes :

* mise à jour du package mariadb-server 

`$ sudo apt update mariadb-server`                                   


## Procédure en cas d'ajout d'un nouvel utilisateur
1. Se connecter au conteneur

`docker start <nom_conteneur>`

2. Démarrer le service mysql

`service mysql start`

3. Dans le fichier user.sql dans le dossier /home, insérer un nouvel utilisateur
```sql
INSERT INTO 'mailbox'.'users'
('id', 'username', 'password' , 'domain',  'foldermail')
VALUES
('3', 'exemple@m1-3.ephec-ti.be',ENCRYPT('value ', CONCAT('$6$', SUBSTRING(SHA(RAND()), -16))),'m1-3.ephec-ti.be',   'm1-3.ephec-ti.be/exemple/');
``` 
## Procédure en cas de départ d'un employé

1. Se connecter au conteneur

`docker start <nom_conteneur>`

2. Démarrer le service mysql

`service mysql start`

3. Dans le fichier user.sql dans le dossier /home, supprimer l'utilisateur
```
DELETE FROM 'mailbox'.'users'
WHERE username=exemple@m1-3.ephec-ti.be
```

# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement du service mail, le premier réflexe est d'aller consulter le fichier des logs dans le dossier **/var/log**

En fonction des différents services, on peut utiliser les commandes suivantes :  

* Vérifier le status

`service _nameservice_ status`

* Vérifier si le sous-domaine existe : 

`dig smtp.m1-3.ephec-ti.be`

`dig mail.m1-3.ephec-ti.be`

* Vérifier les connexions SMTP (port 25):

`docker exec -it <nom du conteneur> /bin/bash`

`netstat -ant | grep 25`

* Vérifier les options de configuration de Dovecot: 

`docker exec -it <nom du conteneur> /bin/bash`

`dovecot -a`

`dovecot -n`

* Vérifier la liste d'attente de postfix: 

`docker exec -it <nom du conteneur> /bin/bash`

`#mailq`

## Erreurs fréquentes

#### La connexion Internet limite certains ports
#### Le firewall bloque le service mail
#### L'authentification pour l'envoi est désactivée
 





