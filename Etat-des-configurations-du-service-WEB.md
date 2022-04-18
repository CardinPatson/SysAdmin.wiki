# Configuration 

**Sites web hébergés:** 

Site vitrine clients: www.m1-3.ephec-ti.be

Site dynamique revendeurs: [b2b.m1-3.ephec-ti.be](b2b.m1-3.ephec-ti.be)

Utilisation de Docker compose pour la création de 4 containers : 

**Création et configuration du container de la DB MySQL:** 

![image](https://user-images.githubusercontent.com/71373221/163572392-9caf0518-5151-4199-aee0-e376b67dc734.png)

**Création de la DB et user :**

![image](https://user-images.githubusercontent.com/71373221/163574502-657e5bf0-ad35-4a9a-91c9-0be6dacf3d0e.png)

**Création de la Table Produit et Insertion de données de test :**

![image](https://user-images.githubusercontent.com/71373221/163575005-3adff4b7-4116-4264-b603-dd85cef7ed12.png)


**Création et configuration du container du serveur Web Nginx :** 

![image](https://user-images.githubusercontent.com/71373221/163572763-b5eb09d9-08fc-4ded-a5ad-f8458659f2d8.png)

**Création et configuration du container pour le site dynamique :**

![image](https://user-images.githubusercontent.com/71373221/163572983-f194d4ef-7a54-4b82-8cb6-20383b391ca4.png)

**Création et configuration du container pour la génération et le renouvellement des certificats :**

![image](https://user-images.githubusercontent.com/71373221/163573220-fafe5d85-382b-4def-b8ec-135574135ed4.png)


**Création de la page web statique: index.html**


**Création de la page web dynamique: index.php**


**Configuration du serveur web : default.conf**

Nous pouvons à présent lancer les containers/services via la commande 

`docker-compose up -d`


# Etat de fonctionnement

Toutes les fonctionnalités ont été configurées. 

On peux vérifier le bon fonctionnement des services via la commande : 

`docker-compose ps`

![image](https://user-images.githubusercontent.com/71373221/163576910-1c45e79b-ff34-4ce8-ac8d-aa2a231b8ed9.png)




