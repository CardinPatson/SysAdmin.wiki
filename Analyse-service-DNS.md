# Besoins techniques

Le client souhaite que ses clients et ses revendeurs puissent accéder aux sites web mis en ligne par la société: le portail public et le site de vente en ligne. Les employés du client doivent être en mesure d'utiliser leur mail à l'extérieur du réseau de l'entreprise. Pour répondre aux besoins du client, il faut mettre en place un serveur de noms (NS) qui fera office de serveur ayant autorité sur la zone M1-3.ephec-ti.be. Ce serveur devra être accessible depuis internet. Il faut prévoir un serveur accessible à partir d'internet et un logiciel DNS. Ce serveur sera le DNS externe du client. 

# Identification et comparaison des solutions possibles
## Descriptif des solutions possibles

Afin de répondre aux besoins du client, nous installerons un logiciel permettant de répondre aux requêtes DNS sur le serveur web de l’entreprise. La zone gérée par ce logiciel contiendra les ressources records des serveurs Web, Mail et VoIP. 

Pour assurer la sécurité de la solution, nous utiliserons la version sécurisée du DNS soit DNSSEC.

Un large panel de logiciels DNS est disponible :  Power DNS, Bind, Dnsmasq, NSD,Knot DNS, YADIFA, Unbound, djbdn, dbndn, pdnsd, MaraDNS, Posadis...

Deux solutions de déploiement sont envisageables : 
1)	Installation dans un conteneur via Docker.
2)	Installation directement sur le serveur VPS.



## Comparatif

![image](https://user-images.githubusercontent.com/71373221/159001391-de0a0345-dafe-46c5-bce9-5c378a2dcb03.png)


## Choix, descriptif précis et justification de la solution

Suite à l'analyse, nous préconisons la solution du NAS parce que <argument 1> et <argument 2>.  Le modèle XX avec des disques durs YY paraît particulièrement adapté au client parce que <argument 3> et <argument 4>.  Le NAS possède en plus un serveur web permettant de consulter les photos depuis l'extérieur du réseau domestique du client.  (etc.) 


## Eléments de configuration

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [x] Installer les disques durs dans les slots prévus. 
- [x] Connecter le NAS au réseau local et le démarrer.  Y accéder depuis le navigateur d'un autre poste via l'adresse xx.xx.xx.xx, et suivre la procédure d'installation. 
- [ ] Sur le PC du client, installer le logiciel ZZZZ pour permettre l'intégration du NAS à l'explorateur de fichiers
- [ ] ... 
- [ ] ... 

