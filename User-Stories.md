<h2>
    US 1 - 103: Dashboard
</h2>

En tant que utilisateur,
 j'aimerai avoir un Dashboard
 qui me permettra d'avoir un accès rapide et simple aux fonctionnalités.

<details>

> Utilisateur: client

<h3> Description </h3>

<p>Le Dashboard dans le cadre de notre projet nous sert de fenêtre principale contenant les différents boutons de fonctionnalités du projet.
    Dans cette page nous trouverons principalement:</p><br>

*  Le bouton Login/Logout qui dirigera vers la page de login du client où il pourra se connecté et se déconnecté si besoin est.
       
*   le bouton Register qui dirigera le client vers la page d'inscription.
       
*  le bouton Settings pour modifier la fréquence d'arrose et la temperature de reference
      
* le bouton Camera qui donnera une vue sur le potage en direct
       
*  le bouton Services qui permet d'avoir des services qui concernent son bake 
       
* le bouton Profil qui contient les informations relatives au client
        
* le bouton Notifications qui perme d'avoir accès aux notifications
      
* le bouton Contact qui permet d'entrer en contact avec l'admin en cas d'éventuels problèmes
         
* le bouton E-shop qui dirigera vers la page où se trouvent les différents produits lié au potage ( graine, bac, …)
</p>
  
Critères d'acceptation

En tant que client, j'aimerai après m'être inscrit avoir un dashboard qui me permettra d'avoir une vue et un accès sur les différents services et fonctionnalité que m'offre l'application.

Scénario 1: 
lorsque j'appuie sur le bouton Dashboard,  j'ai les boutons:
* Logout: lorsque j'appuie ce bouton il me dirige vers  la page de déconnexion  afin que je puisse me déconnecté
* Settings: lorsque j'appuie sur ce bouton, j'accède à la page des paramètres c'est à dire je sais voir les informations liées à la température et à l'humidité de la terre
*  Camera: lorsque j'appuie ce bouton, je sais voir la plante en direct
* Services: ce bouton me permettra après avoir appuyé dessus d'avoir accès  aux services offerts relatif à l'entretient et à la présentation de mon bac
* Profil : Ce bouton me permet d'avoir accès à mes données personnelles ; c'est mon espace en tant que propriétaire d'un bac.
* Notifications: lorsque j'appuie sur ce bouton,  je sais voir mes notifications.
* Contact: ce bouton me permet en cas d'aide de contacter le service d'aide.
* E-shop: Lorsque j'appuie sur ce bouton, j'ai accès aux produits que je peux acheter pour mon potager.


<h3> Critères d'acceptation </h3>

En tant que client, j'aimerai après m'être inscrit avoir un dashboard qui me permettra d'avoir une vue et un accès sur les différents services et fonctionnalité que m'offre l'application.

Scénario 1: 
lorsque j'appuie sur le bouton Dashboard, j'ai les boutons:

* Logout: lorsque j'appuie ce bouton il me dirige vers la page de déconnexion afin que je puisse me déconnecté

* Settings: lorsque j'appuie sur ce bouton, j'accède à la page des paramètres c'est à dire je sais voir les informations liées à la température et à l'humidité de la terre

* Camera: lorsque j'appuie ce bouton, je sais voir la plante en direct

* Services: ce bouton me permettra après avoir appuyé dessus d'avoir accès  aux services offerts relatif à l'entretient et à la présentation de mon bac

* Profil : Ce bouton me permet d'avoir accès à mes données personnelles ; c'est mon espace en tant que propriétaire d'un bac.

* Notifications: lorsque j'appuie sur ce bouton,  je sais voir mes notifications.

* Contact: ce bouton me permet en cas d'aide de contacter le service d'aide.

* E-shop: Lorsque j'appuie sur ce bouton, j'ai accès aux 

</details>

------

<h2>
    US 2 - 107 Live camera
</h2>

En tant que utilisateur, j'aimerai avoir un visuel en direct sur le potager.

<details>

> Utilisateur: client*
<h3> Description </h3>

* Lorsque l'utilisateur cliquera sur le bouton "potager" de son Dashboard il verra afficher dans une section de la page des images vidéo. Ces images seront le transfert direct des images de la caméra (placée dans le potager).Les images ne seront pas enregistrées, il ne sera donc pas possible de revoir des évènements précédents. 

* Les images apparaîtront grâce à un système de caméra connectée. Cette caméra possède une adresse IP. Grâce à une communication entre la caméra et le vps via les adresses IP nous récupérerons les images en direct sur le vps.

<h3> Critères d'acceptation </h3>

En tant qu'utilisateur je m'attends à voir en direct des images de mon potager sur l'application à tout moment de la journée.

<h3> Cas d'échec </h3>

* Du coté client si la caméra n'est pas connecté ou/et problème de connectivité un message d'erreur apparaître à la place des images.

</details>

-----

<h2>
     US 3 - 102: Sign-in 
</h2>

En tant que utilisateur, j'aimerai avoir une page d'inscription pour pouvoir m'inscrire sur l'application.

<details>
    
Une page sign-in permettra à un utilisateur de s'inscrire sur l'application,
un formulaire composé de : pseudo, mot de passe, nom, prénom, date de naissance, e-mail, sexe, adresse, ville, code postal.

le mot de passe contiendra des conditions : 8 caractères minimum, doit contenir une majuscule, un chiffre et un caractère spécial.

le e-mail : contiendra une vérification pour savoir si le mail n'a pas déjà été utilisé, une requête sera envoyé à la data base.

le sexe seront des boutons radio pour homme ou femme.

date de naissance sera un calendrier permettant de choisir ca date de naissance.

tous les champs seront obligatoire.

le formulaire contiendra une dernière condition pour le faire valider, tout les champs input devront être remplis ainsi que respecter les conditions précédentes.


<h3> Critère d'acceptation </h3>

En tant que utilisateur, j'aimerai avoir un formulaire me permettant de m'inscrire sur l'application en toute sécurité, avec des critères de vérification tel que une adresse e-mail déjà utilisé.

</details>

-------
<h2>
    US 4 - 101: Login
</h2>

En tant que utilisateur, j'aimerai avoir une page de login pour me connecter à mon compte.

<details>
Une page login contenant un input pseudo et mot de passe permettra à l'utilisateur de se connecter à l'application, des requêtes seront envoyé à la data base pour vérifier les inputs, une fois la vérification bien terminé
l'utilisateur chargera une nouvelle page qui sera le Dashboard, en cas de mauvaise vérification un message d'erreur s'affichera "mot de passe ou pseudo incorrect"
</details>

-------

<h2>
   US 5 - 104: Mot de passe oublié
</h2>

En tant que utilisateur, lorsque j'oublie mon mot de passe, j'aimerais avoir accès à une procédure de renouvellement du mot de passe maître.

<details>

*Utilisateur: client"
*Estimation du temps: 5h*
*Responsable : Daxhelet Nicolas

### Description

Dans l'activité *Sign in*, en dessous du formulaire de connection, se trouve un lien *mot de passe oublié ?*

Ce lien mène à un formulaire permettant d'entrer son adresse email pour obtenir un code temporaire pour accéder à un formulaire protégé visant à modifier les mot de passe maître des comptes utilisateurs.

### Critères d'acceptation

* En tant qu'utilisateur, j'ai accès à un lien *mot de passe oublié?* dans mon écran de connection.

* En tant qu'utilisateur, cliquer sur le lien *mot de passe oublié* m'amène à un premier formulaire me demandant d'introduire mon adresse email.

* En tant qu'utilisateur, envoyer mon adresse mail dans le premier formulaire me permet de reçevoir, par mail un code secret temporaire

* En tant qu'utilisateur, encoder mon code secret temporaire me donne accès à  un deuxieme formulaire me permettant d'entrer un nouveau mot de passe et puis de le confirmer

* En tant qu'utilisateur, après avoir suivi la procédure de modification de mot de passe, je m'attends à pouvoir me log in avec mon nouveau mot de passe

### Prérequis


* Il existe une activité *Log In* sur l'application

* Il existe une API permettant la récupération d'informations sur un utilisateur et la modification de ces informations

</details>

------

<h2>
    US 6- 111: Compte personnel
</h2>

<details>

En tant q'utilisateur, j'aimerai avoir accès à mes propres informations et les modifier afin de les mettre à jour en cas de changement.

> Utilisateur: client*


<h3> Description </h3>

Lorsque l'utilisateur sera enregistré et connecté il pourra accéder à ses information via le lien Profil. Sur cette page il pourra y retrouver ;

* Son nom, prénom,

* Sa date de naissance,

* Son adresse mail,

* Son numéro de téléphone,

* Son adresse

* Ses produits achetés sur le e-shop

Il pourra modifier toutes ces informations (sauf ses produits) via un bouton "Modifier". Une fois cliqué, les champs des informations seront accessible et modifiable. Lorsqu'il aura cliqué sur le bouton "Enregistrer" toutes les modifications seront mises à jour dans la base de données. 

<h3> Critères d'acceptation </h3>

En tant qu'utilisateur je m'attends à voir mes informations sur la page Profil et de pouvoir les modifier et enregistrer.

</details>

----

<h2>
    US 7 - 105 Support personnel
</h2>

En tant que utilisateur, j'aimerai avoir accès a un support personnel pour régler les éventuels problèmes (en cas de problèmes).

<details>

> Utilisateur: client*
> Estimation du temps: 10h*

<h3> Description </h3>

Lorsque l'utilisateur sera connecté il pourra cliqué sur le bouton "Support Personnel" du Dashboard et accéder à une page. Cette page lui permettra de contacter l'administrateur via un bouton "Formulaire de contact" ou via un bouton "Chat live". 

* Dans le formulaire de contact il pourra remplir les champs "sujet" et "description". Grâce à un bouton "Envoyer" le formulaire sera envoyé à l'adresse de l'administrateur (déjà présente dans la base de donnée). Ce formulaire de contact arrivera sous forme de mail à m'administrateur avec le nom, l'adresse mail et la demande du client.

* Le chat live lui permettra de communiquer directement avec l'administrateur (si ce dernier est connecté) avec les échanges de messages instantanés.

<h3> Critères d'acceptation </h3>

* En tant qu'utilisateur lorsque je rencontre un soucis ou lorsque j'ai une question, je m'attends à pouvoir contacter l'administrateur de manière simple et rapide. 

* En tant qu'utilisateur, lorsque j'envoie mon formulaire de contact via le bouton "Envoyer" je m'attends à avoir un message de confirmation indiquant que le message à bien été transféré. 


* En tant qu'utilisateur je m'attends à pouvoir accéder au chat et d'échanger des messages avec l'administrateur. Je verrai apparaître mon nom et celui de l'administrateur dans le chat. 

<h3> Cas d'erreurs </h3>

* En cas d'erreur lors de l'envoie de formulaire un message apparaître en indiquant que les message n'a pas pu être transféré et qu'il faudra essayer plus tard. Si l'erreur est du à un problème de connexion avec les mails le client ne recevra pas d'indication à ce sujet.

* En cas d'erreur lors du chat, un message indiquant que la communication a échouée apparaîtra dans le chat en rouge. 

Dans les deux cas, l'administrateur ne recevra pas les demandes du client. 

<h3> Prérequis </h3>

* Avoir les informations du client dans la DB

* Avoir un API permettant d'accéder au formulaire et au chat

* Avoir un frontend avec les boutons et les liens vers les pages

</details>

------

<h2>
    US 8 - 106: Service statistiques
</h2>

En tant que utilisateur, j'aimerai avoir accès a un panneau de configuration me permettant consulter les constantes de mon potagenial et d'ajuster les réglages de mes outils.

<details>

_Estimation du temps: 10h_

_Responsable : Daxhelet Nicolas (US personelle)_

### Description

Une fois l'utilisateur connecté, il peut sélectionner l'activité *Outils* du dashboard pour être mené à un tableau de configuration. 

Celui-ci affiche les variables du potagenial de l'utilisateur :
* Température ambiante
* Température et humidité du sol
* Dernière heure d'arosage et quantité d'eau administrée

De plus, il donne accès aux réglages des appareils associés au compte utilisateur :
* Identification et diffusion temps réel de la caméra
* Identification et réglages de la sonde
* Réglages de la fréquence d'arosage

### Critères d'acceptation

* En tant qu'utilisateur, lorsque je suis propriétaire d'un potagénial, je m'attends à avoir un contrôle sur la fréquence d'arosage et la température de son environnement.
* En tant qu'utilisateur, lorsque je désire consulter les variables ou les paramètres de mon potagenial, je m'attends à pouvoir y accéder facilement depuis le dashboard.
* En tant qu'utilisateur, lorsque je suis connecté à mon activité *Outils*, je m'attends à avoir un visuel sur mon potagenial, au travers d'une caméra.

### Cas d'erreurs

* En cas d'erreur de connexion à la caméra ou d'affichage des variables, je m'attends à trouver facilement un bouton de contact aux techniciens

### Prérequis

* Être connecté à un compte utilisateur disposant d'un potagenial

* Disposer de matériel hardware installé sur un potagenial

* Disposer d'un dashboard (main activity)
</details>

-------

<h2>
    US 9 - 303: Arrosoir
</h2>

En tant qu'utilisateur, j'aimerai avoir un arrosoir automatique pour pouvoir arroser mon potager à distance.

<details>
    tmp
</details>

-------

<h2>
    US 10 - 305: Matériel potager
</h2>

En tant qu'utilisateur, j'aimerai avoir un bac, des graines et tout le matériel adéquat afin de faire un vrai potager.

<details>
    tmp
</details>

------

<h2>
    US 11 - 109: e-shop
</h2>

En tant que utilisateur, j'aimerai avoir accès a un shop permettant d'acheter des graines.

<details>
    tmp
</details>

------

<h2>
    US 12 - 301: Thermomètre
</h2>

En tant qu'utilisateur, j'aimerai avoir un thermomètre dans mon potager pour rester informer de la température.

<details>
    tmp
</details>

------

<h2>
    US 13 - 302: Get température
</h2>

En tant qu'utilisateur, j'aimerai avoir une sonde dans mon potager afin de rester informé de température.

<details>

<h3> Description </h3>

Une sonde permettra de savoir la température ainsi que la température du sols, ses information seront envoyé depuis la sonde et récupéré par l'API afin de les afficher dans les statistique dans statistique qui se trouve dans le Dashboard.

L'affichage sera simple et claire, le titre suivit des statistiques, les titres seront température du sols et température.

<h3> Critère d'acceptation </h3>


En tant qu'utilisateur j'aimerai voir les statistiques de mon potager, affiché avec des valeurs fiables en constance, avec un affichage rapide et claire.
Les températures seront affiché en degré celsius.
</details>

------


<h2>
    US 14- 203: Payement sécurisé
</h2>

En tant qu'utilisateur, j'aimerai avoir un moyen de payement sécurisé afin de payer mes achats.

<details>
    tmp
</details>

-------

<h2>
    US 15- 108: Settings outils
</h2>

En tant qu'utilisateur, j'aimerai avoir accès aux paramètres de l'application afin de les données liées à la température ou la fréquence d'arrosage.

<details>
   
> Utilisateur: client*

</details>

-------

<h2>
    US 16 - 401: Sécurité accès réseau
</h2>

En tant qu'utilisateur, j'aimerai avoir un accès au réseau sécurisé pour éviter les intrusions des utilisateurs malveillants.

<details>
    tmp
</details>

------

<h2>
    US 17 - 402: Sécurité données utilisateur
</h2>

En tant qu'utilisateur, j'aimerai avoir une sécurité des données utilisateur afin d'éviter les fuites de données.

<details>
    tmp
</details>

-----

<h2> 
   US 18 - 403: Sécurité transfert de données
</h2>

En tant qu'administrateur, j'aimerai avoir un transfert de données sécurisé pour éviter les fuites et détournements de données.

<details>

> Utilisateur: administrateur*

</details>

-----

<h2> 
   US 19 - 110: Dashboard administrateur
</h2>

En tant qu'administrateur de l'application, je souhaite avoir un Dashboard afin d'accéder à différentes fonctionnalités de mon application.

<details>

> Utilisateur: administrateur*

<h3> Description </h3>

Une fois l'administrateur connecté à son compte, il aura accès à l'application en tant qu'administrateur. Ce compte lui permettra d'avoir un Dashboard différent. Sur ce Dashboard il pourra accéder aux différents pages via des bouton-icon;

* Une page "Modifier le e-shop

* Une page "Liste des clients"

* Une page "Messages"

<h3> Critère d'acceptation </h3>

En tant qu'administrateur je m'attends à avoir un Dashboard différent de mes clients.
En tant qu'administrateur je m'attends à pouvoir accéder à différentes sections de l'application via des boutons du Dashboard. 

</details>

-----

<h2> 
   US 20 - 112: Modification du e-shop
</h2>

En tant qu'administrateur de l'application, je souhaite pouvoir modifier le e-shop afin de le laisser à jour pour mes clients.

<details>

> Utilisateur: administrateur*

</details>

-----

<h2>
   US 21 - 113: Contact avec les clients
</h2>

En tant qu'administrateur de l'application, je souhaite avoir un espace de contact avec mes clients afin de pouvoir répondre à leurs questions.


<details>

> Utilisateur: administrateur

</details>

-----

<h2> 
    US 22 - 114: Profils des clients
</h2>

En tant qu'administrateur de l'application je souhaite pouvoir accéder à une liste de mes clients afin d'avoir un visuel de mes clients.

<details>

> Utilisateur: administrateur*

<h3> Description </h3>

Lorsque l'administrateur voudra avoir accès au profil d'un de ces clients, il va devoir se rendre sur son Dashboard, sur le bouton "Profil des clients". Via ce bouton, une liste des clients va s'afficher, ainsi qu'une barre de recherche. Lorsque l'administrateur choisit le client, le profil de ce dernier va s'ouvrir.

Pour chaque client, l'administrateur aura ses informations pour le contacter ainsi que les achats que celui-ci a fait.

<h3> Critères d'acceptation </h3>

</details>



## Codes numériques

Les US sont numérotées selon un code numérique :

* 1XX correspond aux US relatives au frontend
* 2XX correspond aux US relatives au backend
* 3XX correspond aux US relatives au hardware
* 4XX correspond aux US relatives à la sécurité