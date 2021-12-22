# Structure de l'API :

> * [Routes /authorization/](https://github.com/nicodax/potagenial/wiki/Routes--authorization)
> * [Routes /help/](https://github.com/nicodax/potagenial/wiki/Routes--help)
> * [Routes /settings/](https://github.com/nicodax/potagenial/wiki/Routes--settings)
> * [Routes /user/](https://github.com/nicodax/potagenial/wiki/Routes--user)

# Routes

Toutes les routes associées à la gestion et la récupération des paramètres des outils du potagénial

## GET /user/:username

Cette route récupère l'entièreté des données de l'utilisateur spécifié dans les paramètres de la requête

> Paramètres                    |       Valeur
> ---                           |       ---
> **username**                  |       {nom d'utilisateur}

## POST /user/login

Cette route permet de connecter un utilisateur

> Body                          |       Valeur
> ---                           |       ---
> **username**                  |       {nom d'utilisateur}
> **password**                  |       {mot de passe}

## POST /user

Cette route permet de créer un utilisateur

> Body                          |       Valeur
> ---                           |       ---
> **username**                  |       {nom d'utilisateur}
> **password**                  |       {mot de passe}
> **firstname**                 |       {prénom de l'utilisateur}
> **lastname**                  |       {nom de famille de l'utilisateur}
> **email**                     |       {email de l'utilisateur}
> **birthdate**                 |       {date de naissance au format YYYY-MM-JJ de l'utilisateur}
> **sexe**                      |       {sexe de l'utilisateur}
> **country**                   |       {pays de l'utilisateur}
> **city**                      |       {ville de l'utilisateur}
> **address**                   |       {rue de l'utilisateur}
> **house_number**              |       {numéro de rue de l'utilisateur}
> **zipcode**                   |       {code postal de l'utilisateur}

## POST /user/logout

Cette route permet de déconnecter un utilisateur

> Body                          |       Valeur
> ---                           |       ---
> **refreshToken**              |       {jeton de rafraîchissement}

## PUT /user/name

Cette route permet de modifier le prénom et/ou le nom de famille de l'utilisateur spécifié

> Body                          |       Valeur
> ---                           |       ---
> **username**                  |       {nom d'utilisateur}
> **firstname**                 |       {prénom de l'utilisateur}
> **lastname**                  |       {nmo de famille de l'utilisateur}

> Headers                       |       Valeur
> ---                           |       ---
> **authorization**             |       bearer {jeton d'accès}

## PUT /user/pwd

Cette route permet de modifier le mot de passe de l'utilisateur spécifié

> Body                          |       Valeur
> ---                           |       ---
> **username**                  |       {nom d'utilisateur}
> **password**                  |       {mot de passe}

> Headers                       |       Valeur
> ---                           |       ---
> **authorization**             |       bearer {jeton d'accès}

## PUT /user/email

Cette route permet de modifier l'adresse email de l'utilisateur spécifié

> Body                          |       Valeur
> ---                           |       ---
> **username**                  |       {nom d'utilisateur}
> **email**                     |       {email de l'utilisateur}

> Headers                       |       Valeur
> ---                           |       ---
> **authorization**             |       bearer {jeton d'accès}

## PUT /user/address

Cette route permet de modifier l'adresse postale de l'utilisateur spécifié

> Body                          |       Valeur
> ---                           |       ---
> **username**                  |       {nom d'utilisateur}
> **country**                   |       {pays de l'utilisateur}
> **city**                      |       {ville de l'utilisateur}
> **address**                   |       {rue de l'utilisateur}
> **house_number**              |       {numéro de rue de l'utilisateur}
> **zipcode**                   |       {code postal de l'utilisateur}

> Headers                       |       Valeur
> ---                           |       ---
> **authorization**             |       bearer {jeton d'accès}