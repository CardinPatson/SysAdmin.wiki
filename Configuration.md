# Conventions et bonnes pratiques pour le repository
- La langue employée dans ce repository ainsi que les commentaires dans les codes sources est le français.
- Les conventions d'usage pour lier les mots sont : 
     - under_score
     - kebab-case : fichiers pouvant se retrouver dans les URLs (ex: petite-patate.html)
     - PascalCase : classes PHP
     - camelCase : méthodes PHP
     - ALL_CAPS : 
     - ...à checker pour mariadb et mysql...
- Les notes de modifications et améliorations sont : 
     - TODO : point restant à développer
     - FIXME : point nécessitant une modification ou une amélioration
- Les sources consultées dans le cadre des recherches nécessaires à la réalisation des différents services sont regroupées sous le titre "Sources" à la fin de chaque page correspondante.
- Les commits sont réalisés avec, comme message, une description du changement.
- Le wiki est divisé en plusieurs sections représentant un service avec ses propres pages : 
     - Analyse     
     - Configuration
     - Documentation
     - Sécurisation
- L'arborescence des fichiers dans le repository est représentée telle que : 
![]()


# Workflow de développement
Après analyse du service, nous développons le DockerFile qui servira de base.
Une fois le DockerFile opérationnel, on passe à la configuration du service. La configuration se base sur le cahier des charges et l'analyse qu'on en a retirée.
Quand les conditions de configuration semblent correctes, on peut se pencher sur la documentation et la sécurisation du service. Comme les configurations ne sont pas toujours terminées en temps et en heure, il arrive que ces 2 points soient démarrés avant mais autant que possible en concertation avec les autres membres du groupe.
Quand la documentation et la sécurisation semblent terminées, on contrôle si le service est opérationnel et que les conditions précitées sont toujours respectées sinon on procède à des ajustements.
Si toutes les conditions sont satisfaites et que le service est opérationnel, alors on soumet le service pour sa validation.
 
![Workflow](https://github.com/CardinPatson/SysAdmin/blob/master/docs/workflow_dev.png) 

# Etat d'avancement et de fonctionnement du prototype

## Service DNS :
- Analyse : Ok
- Configuration : Ok
- Documentation : Ok
- Sécurisation : Ok

Configuré et testé, documentation encore à faire

## Service Web :
- Analyse : Ok
- Configuration : Ok
- Documentation : Ok
- Sécurisation : Ok

Configuré, mais bug en cours de résolution : Les utilisateurs internes ne peuvent pas utiliser le service.  

## Service Réseau Interne : 
- Analyse : Ok
- Configuration : 
- Documentation : Ok
- Sécurisation : 

En cours de configuration

## Service Mail :
- Analyse : 
- Configuration : Ok
- Documentation : Ok
- Sécurisation :  

## Service VoiP :
- Analyse : 
- Configuration : 
- Documentation : 
- Sécurisation : 

# Organisation du travail

Description du mode de fonctionnement 
Nous avons décidé d'une réunion hebdomadaire minimum à planifier selon les disponibilités de chacun. Il n'a pas toujours été évident de régler ça compte tenu de tous les travaux parallèles mais en fin de compte, la nuit compte aussi.
Le projet a démarré avec la rédaction des Ressources Records du service DNS. Une fois ça mis en place, nous en avons fait l'analyse, la configuration la documentation et la sécurisation dans la foulée.
Ensuite, les vps ont été inaccessibles pendant un temps plus ou moins long selon le vps et donc nous sommes tous partis dans des directions différentes afin de compléter un maximum les différents points qui ne requerraient pas leur utilisation. Nous avons perdu pas mal de temps entre les nombreuses questions au sujet du cahier des charges et des différentes solutions à y apporter et les vps au point mort donc, nous n'avons pas vraiment eu le temps de nous pencher sur les compétences avancées. A une semaine de de la fin des cours, la priorité est de terminer nos compétences de base.

## Bilan 1 au 15/03 

Le DNS est fonctionnel et les différentes tâches ont été partagées. La réunion hebdomadaire nous permet de partager nos questions au sujet des zones d'ombre du cahier des charges.

## Bilan 2 au /XX 

Qu'est ce qui fonctionne?  Qu'est ce qui ne fonctionne pas?  Les mesures prises la dernière fois sont-elles efficaces?  Que modifie-t'on pour la suite

Etc.  

