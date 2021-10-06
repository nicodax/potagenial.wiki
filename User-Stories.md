<h2>
    US 1 - 103: Dashboard
</h2>

En tant que utilisateur,
 j'aimerai avoir un Dashboard
 qui me permettra d'avoir un accès rapide et simple aux fonctionnalités.

<details>

> Utilisateur: client

<h3> Description </h3>

Le Dashboard dans le cadre de notre projet nous sert de fenêtre principale contenant les différents boutons de fonctionnalités du projet.
Dans cette page nous trouverons principalement:

* le bouton de Login/Logout qui dirigera vers la page de login du client où il pourra se connecté et se déconnecté si besoin est.

* le bouton **Register** qui dirigera le client vers la page d'inscription.

* le bouton **Settings** pour modifier la fréquence d'arrose et la temperature de reference

* le bouton Camera qui donnera une vue sur le potage en direct

* le bouton Services qui permet d'avoir des services qui concernent son bake 

* le bouton profil qui contient les informations relatives au client

* le bouton Notifications qui perme d'avoir accès aux notifications

* le bouton contact qui permet d'entrer en contact avec l'admin en cas d'éventuels problèmes

* le bouton E-shop qui dirigera vers la page où se trouvent les différents produits lié au potage ( graine, bac, ...)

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
</details>

> Critère d'acceptation
>> En tant que utilisateur, j'aimerai avoir un formulaire me permettant de m'inscrire sur l'application en toute sécurité, avec des critères de vérification tel que une adresse e-mail déjà utilisé.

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
    US - 105 Support personnel
</h2>

En tant que utilisateur, j'aimerai avoir accès a un support personnel pour régler les éventuels problèmes (en cas de problèmes).

<details>
    tmp
</details>

------

<h2>
    US - 106: Service statistiques
</h2>

En tant que utilisateur, j'aimerai avoir un affichage des données de mon potager (ex : température extérieure , température du sols, humidité , dernière heure d'arrosage).

<details>
    tmp
</details>

<h4>
    <code>US - 107</code> Live caméra
</h4>

En tant que utilisateur, j'aimerai avoir un visuel en direct sur le potager.

<details>
    tmp
</details>

<h4>
    <code>US - 108</code> Settings outils
</h4>

En tant qu'utilisateur, j'aimerai avoir accès aux paramètres de l'application afin de modifier mes données ou la fréquence d'arrosage.

<details>
    tmp
</details>

<h4>
    <code>US - 109</code> e-shop
</h4>

En tant que utilisateur, j'aimerai avoir accès a un shop permettant d'acheter des graines.

<details>
    tmp
</details>

<h4>
    <code>US - 203</code> Payement sécurisé
</h4>

En tant qu'utilisateur, j'aimerai avoir un moyen de payement sécurisé afin de payer mes achats.

<details>
    tmp
</details>

<h4>
    <code>US - 301</code> Thermomètre
</h4>

En tant qu'utilisateur, j'aimerai avoir un thermomètre dans mon potager pour rester informer de la température.

<details>
    tmp
</details>

<h4>
    <code>US - 302</code> Sonde arduino
</h4>

En tant qu'utilisateur, j'aimerai avoir une sonde Arduino dans mon potager afin de rester informé de l'humidité.

<details>
    tmp
</details>

<h4>
    <code>US - 303</code> Arrosoire
</h4>

En tant qu'utilisateur, j'aimerai avoir un arrosoir automatique pour pouvoir arroser mon potager à distance.

<details>
    tmp
</details>

<h4>
    <code>US - 304</code> Caméra
</h4>

En tant qu'utilisateur, j'aimerai avoir une caméra pour pouvoir observer mon potager à distance.

<details>
    tmp
</details>

<h4>
    <code>US - 305</code> Matériel potager
</h4>

En tant qu'utilisateur, j'aimerai avoir un bac, des graines et tout le matériel adéquat afin de faire un vrai potager.

<details>
    tmp
</details>

<h4>
    <code>US - 401</code> Sécurité accès réseau
</h4>

En tant qu'utilisateur, j'aimerai avoir un accès au réseau sécurisé pour éviter les intrusions des utilisateurs malveillants.

<details>
    tmp
</details>

<h4>
    <code>US - 402</code> Sécurité données utilisateur
</h4>

En tant qu'utilisateur, j'aimerai avoir une sécurité des données utilisateur afin d'éviter les fuites de données.

<details>
    tmp
</details>

<h4>
    <code>US 22 - 114</code> Profils des clients
</h4>

En tant qu'utilisateur, j'aimerai avoir un transfert de données sécurisé pour éviter les fuites et détournements de données.

<details>
    tmp
</details>

## Codes numériques

Les US sont numérotées selon un code numérique :

* 1XX correspond aux US relatives au frontend
* 2XX correspond aux US relatives au backend
* 3XX correspond aux US relatives au hardware
* 4XX correspond aux US relatives à la sécurité