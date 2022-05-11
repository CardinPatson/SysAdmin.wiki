# Besoins techniques

Outre les adresses mails génériques telles que contact@woodytoys.be redirigée chez la secrétaire et b2b@woodytoys.be, redirigée chez les commerciaux, tous les employés doivent avoir leur propre adresse mail au format nom.prenom@woodytoys.be.
Envoi et consultation des mails depuis les postes de l'entreprise mais également à domicile ou en déplacement.
Il s'agit d'implémenter une infrastructure mail classique avec 
- un serveur SMTP pour l'envoi des mails
- un serveur POP/IMAP pour la récupération des mails

# Identification et comparaison des solutions possibles
#### Serveur SMTP
- Postfix : Postfix est un MTA, Mail Transfer Agent. Il est rapide, facile à administrer et sécurisé.
- Mail-in-a-box : Son objectif est de permettre à tout utilisateur de transformer un nouveau système cloud en un serveur de messagerie. Il est donc MTA et MDA à la fois.
- Exim : Le nom signifie EXperimental Internet Mailer. Basé au départ sur smail, il est l'un des MTA les plus flexibles et robustes.
- qmail : Il possède une architecture modulaire, efficace et sécurisé grâce à un ensemble de commandes simples.
- SendMail : Sendmail est très flexible et supporte un large éventail de moyens de transfert et de livraison de mails mais est très critiqué pour sa lenteur, sa complexité et sa maintenance difficile.

#### Serveur POP/IMAP
- Dovecot : Ecrit pour les systèmes de type Linux/UNIX, Dovecot a été conçu avec principalement une politique de sécurité. Aussi bien utilisé pour les petites que pour les grandes installations, il est rapide, simple à mettre en place et ne nécessite que très peu de mémoire et aucune administration particulière.
- hMail : Gratuit et opensource, c'est un serveur de messagerie complet qui prend en charge IMAP, SMTP et POP3. Il peut se connecter à l'antivirus pour analyser tous les emails entrants et sortants.
- Cyrus : Objectif de fiabilité et d'extensibilité optimales
- Courier : Avec une évolutivité horizontale pratiquement infinie, ce serveur d'entreprise rapide et évolutif utilise Maildir, une structure de répertoires particulière utilisées pour sauvegarder les mails. 

## Comparatif (non finalisé)
#### SMTP
| Solution | OS  | IPv6	| Documentation	|  Prix	| Particularités |
|---   |---	|---	|---	|---	|---   |
|Postfix | Unix |  Oui|  Complète | Gratuit/Opensource | deuxième serveur de messagerie le plus populaire derrière Exim |
|Exim 	 | Unix|  Oui|  Complète | Gratuit/Opensource |  MTA par défaut de Debian GNU/Linux    |
|qmail  | Unix |   ?	|   Correcte | Lociciel libre | À ce jour, aucune faille de sécurité n'a été trouvée  |
|SendMail | Unix, Windows|  Oui|  Complète | Gratuit/Opensource | Le ver Morris, un des premiers vers informatiques a profité d'une porte dérobée, utilisée en débogage pour se propager |

#### POP/IMAP
| Solution | OS  | IPv6	| Documentation	|  Prix	| Particularités |
|---   |---	|---	|---	|---	|---   |
|Dovecot | GNU/Linux/BSD/MacOsX | Oui|  Très complète 	|  Gratuit/Opensource	| Capacité d'auto-guérison |
|hMail  |  Windows | Oui|  Correcte 	|   Gratuit/Opensource	| Anti-Spam intégré  |
|Cyrus |  Unix |  Oui|  Correcte |  Gratuit/Opensource | Gestion de très grandes quantités de comptes de courrier électronique  |
|Courier | Linux  |  Oui   |   Pas énorme  |  Version d'essai gratuite   | Sa seule limitation pratique est le réseau disponible et la bande passante.    |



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

https://alternativeto.net/software/postfix/

https://alternativeto.net/software/dovecot/

https://fr.wikipedia.org/wiki/Sendmail

https://fr.wikipedia.org/wiki/Qmail

https://fr-academic.com/dic.nsf/frwiki/1393258

https://en.wikipedia.org/wiki/Postfix_(software)

https://www.dovecot.org/

https://www.logiciels.pro/logiciel-saas/dovecot/#:~:text=Nous%20avons%20identifi%C3%A9%20pr%C3%A8s%20de,43%20euros%20par%20licence%20utilisateur.

http://fr.softoware.org/apps/download-dovecot-for-linux.html

https://fr.wikipedia.org/wiki/Cyrus_(logiciel)

https://www.courier-mta.org/imap/

https://www.courier-mta.org/imap/

http://www.courier-mta.org/

https://www.logiciels.pro/logiciel-saas/courier/
