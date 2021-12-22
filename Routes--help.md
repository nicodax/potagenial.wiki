# Structure de l'API :

> * [Routes /authorization/](https://github.com/nicodax/potagenial/wiki/Routes--authorization)
> * [Routes /help/](https://github.com/nicodax/potagenial/wiki/Routes--help)
> * [Routes /settings/](https://github.com/nicodax/potagenial/wiki/Routes--settings)
> * [Routes /user/](https://github.com/nicodax/potagenial/wiki/Routes--user)

# Routes

Toutes les routes associées au service d'aide des clients de l'application

## GET /help/emails

Cette route récupère les emails nécessaires à l'envoi du formulaire de support technique de l'application

### Requête

> Headers                       |       Valeur
> ---                           |       ---
> **authorization**             |       bearer {jeton d'accès}

### Réponse

OK :

```json
[
    {
        "email_user": "[[EMAIL CIBLE]]",
        "email_client": "[[EMAIL CLIENT]]",
        "password_client": "[[MOT DE PASSE DE L'EMAIL CLIENT]]"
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