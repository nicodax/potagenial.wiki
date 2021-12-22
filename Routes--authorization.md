# Structure de l'API :

> * [Routes /authorization/](https://github.com/nicodax/potagenial/wiki/Routes--authorization)
> * [Routes /help/](https://github.com/nicodax/potagenial/wiki/Routes--help)
> * [Routes /settings/](https://github.com/nicodax/potagenial/wiki/Routes--settings)
> * [Routes /user/](https://github.com/nicodax/potagenial/wiki/Routes--user)

# Routes

Toutes les routes associées à l'autorisation de l'accès à l'API

## GET /authorization/authenticated

Cette route vérifie la validité d'un jeton d'accès spécifié dans le Header de la requête HTTP.

### Requête

> Headers                       |       Valeur
> ---                           |       ---
> **authorization**             |       bearer {jeton d'accès}

### Réponse

OK :

```json
{
    "authenticated": true
}
```

En-tête d'autorisation absent :

```json
Unauthorized
```

En-tête d'autorisation invalide :

```json
Forbidden
```

## POST /authorization/token

Cette route permet de générer un nouveau jeton d'accès sur base d'un jeton de rafraîchissement spécifié dans les paramètres du body

### Requête

> Body                          |       Valeur
> ---                           |       ---
> **token**                     |       {jeton de rafraîchissement}

### Réponse

OK :

```json
{
    "accessToken": "[[JETON D'ACCES]]"
}
```

Paramètres du corps de la requête absents :

```json
[
    {
        "msg": "Invalid value",
        "param": "token",
        "location": "body"
    }
]
```

Jeton de rafraîchissement invalide :

```json
Forbidden
```