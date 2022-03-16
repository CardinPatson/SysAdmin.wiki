# Besoins techniques

Le client souhaite que ses clients et ses revendeurs puissent accéder aux sites web mis en ligne par la société: le portail public et le site de vente en ligne. Les employés du client doivent être en mesure d'utiliser leur mail à l'extérieur du réseau de l'entreprise. Pour répondre aux besoins du client, il faut mettre en place un serveur de noms (NS) qui fera office de serveur ayant autorité sur la zone M1-1.ephec-ti.be. Ce serveur devra être accessible depuis internet. Il faut prévoir un serveur accessible à partir d'internet et un logiciel DNS. Ce serveur sera le DNS externe du client. 

# Identification et comparaison des solutions possibles

|Server	| BSD |	Solaris	| Linux | Mac OS X | Windows |
|:-----------------------|:----:|:----:|:----:|:----:|:----:|
Microsoft DNS |	No |	No |	No |	No |	Included |
PowerDNS |	Yes|	Yes |	Yes|	Beta|	No|
Secure64 DNS Authority |	No|	No|	Yes|	No|	No|
Secure64 DNS Cache|	No|	No|	Yes|	No|	No|
Knot DNS|	Yes|	No|	Yes|	Yes|	No|
pdnsd|	|Yes|	Partial|	Yes|	Yes|	No|
djbdns	|Yes|	Yes|	Yes|	Yes|	No|
Dnsmasq	|Yes|	Yes|	Yes	|Yes|	No|
NSD	|Yes|	Yes|	Yes|	Yes|	No|
YADIFA	|Yes|	Yes|	Yes	|Yes|	No|
MaraDNS	|Yes|	Yes |	Yes|	Yes|	Partial|
Simple DNS Plus	|No	|No|	No|	No|	Yes|
Cisco Network Registrar|	No|	Yes|	Yes|	No|	Yes|
BIND	|Yes|	Yes|	Yes|	Yes|	Yes|
Unbound	|Yes|	Yes|	Yes|	Yes|	Yes|
Posadis	|Yes|	Yes|	Yes|	Yes|	Yes|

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

