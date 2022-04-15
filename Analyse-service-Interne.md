# Besoins techniques

Traduction du CdC en besoins techniques.  


Par ex : Le client a besoin de sauvegarder 2000  photos chaque mois => il faut une solution de stockage avec backup, capable de sauvegarder 2000 photos * 5 Mo par mois.  Le client souhaite que sa solution soit valable au moins 4 ans => Il faut prévoir un stockage de minimum 500 Go, soit sur le cloud, soit en local.  

L'entreprise WoodyToys comporte un atelier où sont fabriqués les jouets, un hangar de
stockage d’où partent les produits vers les revendeurs, le bureau du directeur
et les bureaux où travaillent les employés parmi lesquels on retrouve des comptables,
des commerciaux et une secrétaire, principaux utilisateurs des services internes.
L'entreprise souhaite être autonome pour la résolution de noms.
Les employés doivent pouvoir communiquer au sein de l'entreprise grâce aux services internes mais ont également un accès à internet.

Afin de réaliser ces objectifs, il faut

* Mettre en place un SOA interne, responsable de la zone interne M1-3.ephec-ti.be
* Mettre en place un resolver, responsable des requêtes des employés

Ces 2 serveurs seront placés en zone sécurisée et n'ont pas accès à internet pour des raisons de sécurité. 
Les requêtes des employés vers internet seront gérées par un forwarder placé en zone DMZ.


# Identification et comparaison des solutions possibles

Par ex : 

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

