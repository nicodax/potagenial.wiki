# Structure de l'API :

> * [Routes /authorization/](https://github.com/nicodax/potagenial/wiki/Routes--authorization)
> * [Routes /help/](https://github.com/nicodax/potagenial/wiki/Routes--help)
> * [Routes /settings/](https://github.com/nicodax/potagenial/wiki/Routes--settings)
> * [Routes /user/](https://github.com/nicodax/potagenial/wiki/Routes--user)

# Routes

Toutes les routes associées à la gestion et la récupération des paramètres des outils du potagénial

## GET /user/:username

Cette route récupère l'entièreté des données de l'utilisateur spécifié dans les paramètres de la requête

### Requête

> Paramètres                    |       Valeur
> ---                           |       ---
> **username**                  |       {nom d'utilisateur}

### Réponse

OK :

```json
[
    {
        "user_username": "[[NOM D'UTILISATEUR]]",
        "user_role": [[ROLE DE L'UTILISATEUR]],
        "user_money": [[COMPTE DE L'UTILISATEUR]],
        "user_firstname": "[[PRENOM DE L'UTILISATEUR]]",
        "user_lastname": "[[NOM DE FAMILLE DE L'UTILISATEUR]]",
        "user_email": "[[EMAIL DE L'UTILISATEUR]]",
        "user_birthdate": "[[DATE DE NAISSANCE DE L'UTILISATEUR]]",
        "user_sexe": "[[SEXE DE L'UTILISATEUR]]",
        "user_country": "[[PAYS DE L'UTILISATEUR]]",
        "user_city": "[[VILLE DE L'UTILISATEUR]]",
        "user_address": "[[RUE DE L'UTILISATEUR]]",
        "user_house_number": [[NUMERO DE RUE DE L'UTILISATEUR]],
        "user_zipcode": [[CODE POSTAL DE L'UTILISATEUR]]
    }
]
```

Utilisateur inconnu :

```json
[]
```

## POST /user/login

Cette route permet de connecter un utilisateur

### Requête

> Body                          |       Valeur
> ---                           |       ---
> **username**                  |       {nom d'utilisateur}
> **password**                  |       {mot de passe}

### Réponse

OK :

```json
[
    {
        "user_username": "[[NOM D'UTILISATEUR]]",
        "accessToken": "[[JETON D'ACCES]]",
        "refreshToken": "[[JETON DE RAFRAICHISSEMENT]]"
    }
]
```

Paramètres du corps de la requête absents :

```json
[
    {
        "msg": "Invalid value",
        "param": "username",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "password",
        "location": "body"
    }
]
```

Mot de passe invalide :

```json
Bad Request
```

Utilisateur inconnu :

```json
[]
```

## POST /user

Cette route permet de créer un utilisateur

### Requête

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

### Réponse

OK :

```json
{
    "accessToken": "[[JETON D'ACCES]]",
    "refreshToken": "[[JETON DE RAFRAICHISSEMENT]]"
}
```

Paramètres du corps de la requête absents :

```json
[
    {
        "msg": "Invalid value",
        "param": "username",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "password",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "firstname",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "lastname",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "email",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "birthdate",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "sexe",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "country",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "city",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "address",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "house_number",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "zipcode",
        "location": "body"
    }
]
```

Utilisateur existant :

```json
Bad Request
```

## POST /user/logout

Cette route permet de déconnecter un utilisateur

### Requête

> Body                          |       Valeur
> ---                           |       ---
> **refreshToken**              |       {jeton de rafraîchissement}

### Réponse

OK :

```json
{
    "msg": "logged out"
}
```

Paramètres du corps de la requête absents :

```json
[
    {
        "msg": "Invalid value",
        "param": "refreshToken",
        "location": "body"
    }
]
```

Jeton de rafraîchissement invalide :

```json
[]
```

## PUT /user/name

Cette route permet de modifier le prénom et/ou le nom de famille de l'utilisateur spécifié

### Requête

> Body                          |       Valeur
> ---                           |       ---
> **username**                  |       {nom d'utilisateur}
> **firstname**                 |       {prénom de l'utilisateur}
> **lastname**                  |       {nmo de famille de l'utilisateur}

> Headers                       |       Valeur
> ---                           |       ---
> **authorization**             |       bearer {jeton d'accès}

### Réponse

OK :

```json
{
    "fieldCount": 0,
    "affectedRows": 1,
    "insertId": 0,
    "serverStatus": 2,
    "warningCount": 0,
    "message": "(Rows matched: 1  Changed: 1  Warnings: 0",
    "protocol41": true,
    "changedRows": 0
}
```

Paramètres du corps de la requête absents :

```json
[
    {
        "msg": "Invalid value",
        "param": "username",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "firstname",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "lastname",
        "location": "body"
    }
]
```

En-tête d'autorisation absent :

```json
Unauthorized
```

En-tête d'autorisation invalide :

```json
Forbidden
```

## PUT /user/pwd

Cette route permet de modifier le mot de passe de l'utilisateur spécifié

### Requête

> Body                          |       Valeur
> ---                           |       ---
> **username**                  |       {nom d'utilisateur}
> **password**                  |       {mot de passe}

> Headers                       |       Valeur
> ---                           |       ---
> **authorization**             |       bearer {jeton d'accès}

### Réponse

OK :

```json
{
    "fieldCount": 0,
    "affectedRows": 1,
    "insertId": 0,
    "serverStatus": 2,
    "warningCount": 0,
    "message": "(Rows matched: 1  Changed: 1  Warnings: 0",
    "protocol41": true,
    "changedRows": 0
}
```

Paramètres du corps de la requête absents :

```json
[
    {
        "msg": "Invalid value",
        "param": "username",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "password",
        "location": "body"
    }
]
```

En-tête d'autorisation absent :

```json
Unauthorized
```

En-tête d'autorisation invalide :

```json
Forbidden
```

## PUT /user/email

Cette route permet de modifier l'adresse email de l'utilisateur spécifié

### Requête

> Body                          |       Valeur
> ---                           |       ---
> **username**                  |       {nom d'utilisateur}
> **email**                     |       {email de l'utilisateur}

> Headers                       |       Valeur
> ---                           |       ---
> **authorization**             |       bearer {jeton d'accès}

### Réponse

OK :

```json
{
    "fieldCount": 0,
    "affectedRows": 1,
    "insertId": 0,
    "serverStatus": 2,
    "warningCount": 0,
    "message": "(Rows matched: 1  Changed: 1  Warnings: 0",
    "protocol41": true,
    "changedRows": 0
}
```

Paramètres du corps de la requête absents :

```json
[
    {
        "msg": "Invalid value",
        "param": "username",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "email",
        "location": "body"
    }
]
```

En-tête d'autorisation absent :

```json
Unauthorized
```

En-tête d'autorisation invalide :

```json
Forbidden
```

## PUT /user/address

Cette route permet de modifier l'adresse postale de l'utilisateur spécifié

### Requête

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

### Réponse

OK :

```json
{
    "fieldCount": 0,
    "affectedRows": 1,
    "insertId": 0,
    "serverStatus": 2,
    "warningCount": 0,
    "message": "(Rows matched: 1  Changed: 1  Warnings: 0",
    "protocol41": true,
    "changedRows": 0
}
```

Paramètres du corps de la requête absents :

```json
[
    {
        "msg": "Invalid value",
        "param": "username",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "country",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "city",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "address",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "house_number",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "zipcode",
        "location": "body"
    }
]
```

En-tête d'autorisation absent :

```json
Unauthorized
```

En-tête d'autorisation invalide :

```json
Forbidden
```