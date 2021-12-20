# Schéma de notre base de données

![db](https://github.com/nicodax/potagenial/blob/main/IPcam/Capture%20d’écran%202021-12-20%20à%2019.43.37.png)

# Description

Notre base de données comprend 8 tables:

* users

Reprend les données des clients. Ses données sont enregistrer lors de l'inscription du client sur l'application. Elle a comme clé primaire users_username qui permet de la lier à d'autres tables.

* orders

Reprend les commandes des clients effectués sur le e-shop de l'application. Le client est identifié grâce à la clé référencée à la table users_username, ainsi qu'à la clé de la table produit.

* products

Reprend les produits disponibles à la vente sur l'application. Sa clé primaire product_name permet de référencer la table dans la table ordres.

* cameras

Reprend les information relatives à la caméra IP. Le client possède un identifiant et un mot de passe pour la caméra.

* sondes

Reprend les informations récoltées par les sondes.

* settings

Reprend les informations du potager. On y retrouve les différentes température, le clients référencé de la table users, la caméra référencée par la table cameras, la sonde référencée par la table sonde, ainsi que les réglages.

* tokens





