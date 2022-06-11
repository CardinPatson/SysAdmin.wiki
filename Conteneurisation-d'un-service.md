# Utilisation de Docker
Dans le cadre du projet, chaque service a été développé dans un conteneur Docker que l'on fait tourner dans un VPS. 
Chaque conteneur possède son propre environnement d'exécution et ses propres répertoires. Il est construit à partir d'une image elle-même créée à partir d'un Dockerfile.

# Démarrage d'un conteneur
`docker run <nom_image>` crée et démarre un conteneur sur base d'une image.
