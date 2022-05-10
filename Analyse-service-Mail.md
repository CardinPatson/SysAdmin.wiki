# Besoins techniques

Outre les adresses mails génériques telles que contact@woodytoys.be redirigée chez la secrétaire et b2b@woodytoys.be, redirigée chez les commerciaux, tous les employés doivent avoir leur propre adresse mail au format nom.prenom@woodytoys.be.
Envoi et consultation des mails depuis les postes de l'entreprise mais également à domicile ou en déplacement.
Il s'agit d'implémenter une infrastructure mail classique avec 
- un serveur SMTP pour l'envoi des mails
- un serveur POP/IMAP pour la récupération des mails

# Identification et comparaison des solutions possibles
Serveur SMTP
- Postfix : Postfix est un MTA, Mail Transfer Agent. Il est rapide, facile à administrer et sécurisé.
- Mail-in-a-box
- Exim : 
- SendMail


Serveur POP/IMAP
- Dovecot : Ecrit pour les systèmes de type Linux/UNIX, Dovecot a été conçu avec principalement une politique de sécurité. Aussi bien utilisé pour les petites que pour les grandes installations, il est rapide, simple à mettre en place et ne nécessite que très peu de mémoire et aucune administration particulière.
- hMail : Gratuit et opensource, c'est un serveur de messagerie complet qui prend en charge IMAP, SMTP et POP3. Il peut se connecter à l'antivirus pour analyser tous les emails entrants et sortants.
- DBMail : Rapide et évolutif, ce serveur IMAP4 et POP3 stocke les emails et les utilisateurs dans une base de données Postgresql, MySQL ou SQLite.

## Descriptif des solutions possibles
- A. Solution Google Cloud : 2To pour 100 euros / an
- B. Solution Cloud X : x To pour xx euros/an
- C. Disque dur 1To + système backup : x euros
- D. NAS de 1To : x euros 


## Comparatif (non finalisé)

| Solution |Prix par an  	|Taille	|  Backup 	|   Autre	|
|---   |---	|---	|---	|---	|
| A     |   	|   	|   	|   	|
| B  	|   	|   	|   	|   	|
| C  	|   	|   	|   	|   	|
| D  	|   	|   	|   	|   	|


## Choix, descriptif précis et justification de la solution

Suite à l'analyse, nous préconisons la solution du NAS parce que <argument 1> et <argument 2>.  Le modèle XX avec des disques durs YY paraît particulièrement adapté au client parce que <argument 3> et <argument 4>.  Le NAS possède en plus un serveur web permettant de consulter les photos depuis l'extérieur du réseau domestique du client.  (etc.) 


## Eléments de configuration

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [x] Installer les disques durs dans les slots prévus. 
- [x] Connecter le NAS au réseau local et le démarrer.  Y accéder depuis le navigateur d'un autre poste via l'adresse xx.xx.xx.xx, et suivre la procédure d'installation. 
- [ ] Sur le PC du client, installer le logiciel ZZZZ pour permettre l'intégration du NAS à l'explorateur de fichiers
- [ ] ... 
- [ ] ... 

Sources

-https://alternativeto.net/software/postfix/
https://alternativeto.net/software/dovecot/
