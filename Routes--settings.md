# Structure de l'API :

> * [Routes /authorization/](https://github.com/nicodax/potagenial/wiki/Routes--authorization)
> * [Routes /help/](https://github.com/nicodax/potagenial/wiki/Routes--help)
> * [Routes /settings/](https://github.com/nicodax/potagenial/wiki/Routes--settings)
> * [Routes /user/](https://github.com/nicodax/potagenial/wiki/Routes--user)

# Routes

Toutes les routes associées à la gestion et la récupération des paramètres des outils du potagénial

## GET /settings/:username

Cette route récupère l'entièreté des paramètres des outils du potagénial de l'utilisateur spécifié dans les paramètres de la requête

### Requête

> Paramètres                    |       Valeur
> ---                           |       ---
> **username**                  |       {nom d'utilisateur}

> Headers                       |       Valeur
> ---                           |       ---
> **authorization**             |       bearer {jeton d'accès}

### Réponse

OK :

```json
[
    {
        "user_username": "[[NOM D'UTILISATEUR]]",
        "camera_id": [[ID DE LA CAMERA ASSOCIEE A L'UTILISATEUR]],
        "sonde_id": [[ID DE LA SONDE ASSOCIEE A L'UTILISATEUR]],
        "settings_temperature_outside": [[TEMPERATURE AMBIANTE DU POTAGENIAL ASSOCIE A L'UTILISATEUR]],
        "settings_temperature_ground": [[TEMPERATURE DU SOL DU POTAGENIAL ASSOCIE A L'UTILISATEUR]],
        "settings_humidity": [[HUMIDITE DU POTAGENIAL ASSOCIE A L'UTILISATEUR]],
        "settings_last_sprinkling": "[[DATE DU DERNIER ARROSAGE AUTOMATIQUE]]",
        "settings_last_sprinkling_quantity": [[QUANTITE DU DERNIER ARROSAGE AUTOMATIQUE]],
        "settings_automatic_sprinkling": [[ETAT (ACTIVE - 1 / DESACTIVE - 0) DE L'ARROSAGE AUTOMATIQUE]],
        "settings_automatic_sprinkling_frequency": [[FREQUENCE DE L'ARROSAGE AUTOMATIQUE]]
    }
]
```

Utilisateur inconnu :

```json
[]
```

En-tête d'autorisation absent :

```json
Unauthorized
```

En-tête d'autorisation invalide :

```json
Forbidden
```

## POST /settings/:username

Cette route modifie les paramètres sur lesquels l'utilisateur connecté a une influence

### Requête

> Paramètres                    |       Valeur
> ---                           |       ---
> **username**                  |       {nom d'utilisateur}

> Headers                       |       Valeur
> ---                           |       ---
> **authorization**             |       bearer {jeton d'accès}

> Body                                    |       Valeur
> ---                                     |       ---
> **automatic_sprinkling**                |       {état d'activation de l'arrosage automatique} ### 0 (désactivé) ou 1 (activé)
> **automatic_sprinkling_frequency**      |       {fréquence en heures de l'arrosage automatique}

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
    "changedRows": 1
}
```

Utilisateur inconnu :

```json
[]
```

Paramètres du corps de la requête absents :

```json
[
    {
        "msg": "Invalid value",
        "param": "automatic_sprinkling",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "automatic_sprinkling_frequency",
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

## POST /settings/sonde/:sonde_id

Cette route est utilisée par la sonde pour modifier les paramètres du potagénial auquel elle est associée

### Requête

> Paramètres                    |       Valeur
> ---                           |       ---
> **sonde_id**                  |       {identificateur unique de la sonde}

> Body                                      |       Valeur
> ---                                       |       ---
> **settings_temperature_outside**          |       {température ambiante en degré Celcius du potagénial}
> **settings_temperature_ground**           |       {température du sol en degré Celcius du potagénial}
> **settings_humidity**                     |       {taux d'humidité en pourcents du potagénial}
> **settings_last_sprinkling**              |       {date au format JJ-MM-YYYY du dernier arrosage du potagénial}
> **settings_last_sprinkling_quantity**     |       {quantité d'eau en mL du dernier arrosage du potagénial}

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

Sonde inconnue :

```json
[]
```

Paramètres du corps de la requête absents :

```json
[
    {
        "msg": "Invalid value",
        "param": "settings_temperature_outside",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "settings_temperature_ground",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "settings_humidity",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "settings_last_sprinkling",
        "location": "body"
    },
    {
        "msg": "Invalid value",
        "param": "settings_last_sprinkling_quantity",
        "location": "body"
    }
]
```
