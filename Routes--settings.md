# Structure de l'API :

> * [Routes /authorization/](https://github.com/nicodax/potagenial/wiki/Routes--authorization)
> * [Routes /help/](https://github.com/nicodax/potagenial/wiki/Routes--help)
> * [Routes /settings/](https://github.com/nicodax/potagenial/wiki/Routes--settings)
> * [Routes /user/](https://github.com/nicodax/potagenial/wiki/Routes--user)

# Routes

Toutes les routes associées à la gestion et la récupération des paramètres des outils du potagénial

## GET /settings/:username

Cette route récupère l'entièreté des paramètres des outils du potagénial de l'utilisateur spécifié dans les paramètres de la requête

> Paramètres                    |       Valeur
> ---                           |       ---
> **username**                  |       {nom d'utilisateur}

> Headers                       |       Valeur
> ---                           |       ---
> **authorization**             |       bearer {jeton d'accès}

## POST /settings/:username

Cette route modifie les paramètres sur lesquels l'utilisateur connecté a une influence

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

## POST /settings/sonde/:sonde_id

Cette route est utilisée par la sonde pour modifier les paramètres du potagénial auquel elle est associée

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
