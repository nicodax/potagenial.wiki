# Structure de l'API :

> * [Routes /authorization/](https://github.com/nicodax/potagenial/wiki/Routes--authorization)
> * [Routes /help/](https://github.com/nicodax/potagenial/wiki/Routes--help)
> * [Routes /settings/](https://github.com/nicodax/potagenial/wiki/Routes--settings)
> * [Routes /user/](https://github.com/nicodax/potagenial/wiki/Routes--user)

# Routes

Toutes les routes associées à l'autorisation de l'accès à l'API

## GET /authorization/authenticated

Cette route vérifie la validité d'un jeton d'accès spécifié dans le Header de la requête HTTP.

> Headers                       |       Valeur
> ---                           |       ---
> **authorization**             |       bearer {jeton d'accès}

## POST /authorization/token

Cette route permet de générer un nouveau jeton d'accès sur base d'un jeton de rafraîchissement spécifié dans les paramètres du body

> Body                          |       Valeur
> ---                           |       ---
> **token**                     |       {jeton de rafraîchissement}