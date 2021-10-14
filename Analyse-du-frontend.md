# Analyse du frontend

<details>

# Besoins techniques
Nous avons trouvé plus judicieux de créer une application mobile qui facilitera la tâche à l'utilisateur en ce sens qu'il pourra avoir accès aux informations qu'il souhaite avoir à tout moment et plus facilement.
Il aura grâce à cette application accès: 
* à la caméra qui servira à visualisé les lieux où se trouve la plante
* à l'e-shop pour commander tout ce qui est matériel manuel (graine, pelle…* * )
* au thermomètre pour savoir quelle température il fait dans le potage et savoir s'il faut l'ajustée ou pas
* au contact d'un technicien en cas de besoin
* à son espace personnel en tant que propriétaire d'un potage
# Identification et comparaison des solutions possibles

Dans le monde en général et celui de l'informatique en particulier, il existe plusieurs méthodes de créations d’application mobile et dans le cadre de notre projet, nous allons nous pencher sur la méthode de création  utilisant les langages de programmation.
Cependant, nous avons une panoplie de langues qui nous permettra d’atteindre cet objectif. 
Nous allons de ce fait en sélectionner quelques-uns question d'étudier leurs avantages et leurs inconvénients dans l’optique de trouver le plus adéquat pour la réalisation de notre projet.

## Solutions possibles
  ### Java
C’est un langage de programmation orienté objet  avec des bibliothèques open source intégrées facilement disponibles pour les utilisateurs.  
JAVA est facile à manipuler et offre la meilleure documentation. Nous pouvons développer les meilleures applications multiplateformes, applications Android, jeux, applications serveur, espace intégré, sites Web.

  ### Kotlin
Considéré comme la version avancée de Java – Kotlin est un langage de programmation statistiquement typé utilisé pour développer des applications Android modernes. Kotlin est vraiment le meilleur langage pour les applications. Il a le potentiel d'influencer d'autres langages de programmation tels que JAVA pour créer des applications performantes et robustes. Certaines applications populaires intégrées à Kotlin sont Trello, Evernote, Coursera et bien d'autres.

  ### Python
Langage de programmation largement accepté, Python est utilisé pour développer des applications Web , des applications de bureau, des outils multimédias, l'apprentissage automatique, un serveur réseau, etc. Des exemples de Python sont YouTube, Instagram et Pinterest. Le langage offre une excellente prise en charge des bibliothèques, une intégration robuste et des capacités de contrôle améliorées.

  ### C++
C++ est considéré comme un choix judicieux pour le développement d'applications mobiles. Il s'agit d'un langage généraliste orienté objet avec des fonctionnalités de manipulation de mémoire génériques et de bas niveau. Utilisé pour le développement d'applications Android et d'applications natives, C++ est utilisé pour développer des jeux, des applications basées sur une interface graphique, des simulations mathématiques en temps réel, des applications bancaires, etc. C++ est populaire auprès des applications de cloud computing car il peut s'adapter rapidement à l'évolution du matériel ou des écosystèmes.

  ### React Native
React native permet de créer des applis natives. Il construit le code source avec Node.js. Il le rend compatible avec Xcode pour iOS et avec l'IDE Android. Son code est écrit pour partie en JavaScript, et pour partie en natif. React Native emploie les mêmes blocs d'interface utilisateur que ceux des applis natives.
Pour réaliser la construction de l'application, il s'appuie sur la bibliothèque jQuery. Il exploite uniquement les éléments compatibles avec l'environnement natif de chaque OS. Il se sert donc des langages natifs Java et Objective-C

## Comparatifs
  ### Java
1. Avantages
  * Développement Android officiel
  * Langage de programmation flexible, polyvalent, portable et indépendant de la 
  plate-forme
  * Interface explicite, langage simplifié et indépendant de la machine et du système
  * Il est supporté par l’environnement de développement Android Studio. Toutefois, 
   c’est un outil de développement assez difficile à maîtriser 
2. Inconvénients
  * Certains bugs peuvent survenir lors de l'exécution de JAVA dans une machine virtuelle – JVM
  * Bibliothèques de classes mal écrites et syntaxe complexe dans certains cas
  * Implémentations complexes en raison d'une mauvaise récupération des ordure

  ### Kotlin
1. Avantages
  * Interopérable et polyvalent et peut facilement surmonter les lacunes de JAVA.
  * Bénéficie d'une prise en charge complète des packages d'installation de Google et IDE, y compris Android et la boîte à outils SDK.
  * Génère un code compact, simple et plus propre par rapport à JAVA

2. Inconvénients 
  * Encore une nouvelle langue sur le marché si difficile à apprendre, alors réfléchissez avant de la choisir.
  * parfois plus lent.
  * Les ressources pour l'apprentissage sont limitées
  * Le fait qu’il soit un nouveau langage fait qu’il y ait pas assez de documentation ou d’exemples pour faciliter l’apprentissage
  ### Python
1. Avantages
  * Rapide, facile à utiliser, rapide à déployer, facile à apprendre et excellente lisibilité.
  * Langage de programmation de haut niveau utilisé pour l'analyse, le calcul de données scientifiques et numériques et pour le développement de logiciels.
  * Un langage interactif utilisé pour créer des applications évolutives et prend en charge les applications GUI .
  * Prend en charge plusieurs systèmes et plates-formes.
  * Possède un vaste ensemble de cadres dont la programmation est flexible.
2. Inconvénients
  * Temps d'exécution lent.
  * Pas si bien avec le développement d'applications mobiles modernes.
  * Ce n'est pas un bon choix pour les tâches gourmandes en mémoire.
  * A quelques inconvénients avec l'accès aux données.

  ### C++ 
1. Avantages
  Rapide et stable et dispose d'un vaste pool de bibliothèques et de compilateurs intégrés prêts à l'emploi.
  * Si on connaît  le C++, on peut rapidement apprendre JAVA, C, C#.
  * Aucun ramasse-miettes ne s'exécute en arrière-plan.
  * Vous pouvez prendre le contrôle total et l'application peut fonctionner sur n'importe quelle plate-forme et tirer parti de n'importe quel matériel.

2. Inconvénients
   * Syntaxe complexe, petite bibliothèque standard.
  * Langage de programmation le plus compliqué à maîtriser.
  * Ne peut pas prendre en charge le ramasse-miettes ou l'allocation dynamique de mémoire.
  * L'orientation objet est tout à fait essentielle par rapport à d'autres langages.

  ### React Native
1. Avantages
  *  React Native fait gagner du temps.
  *  Il permet la création d'applications hybrides poussées nouvelle génération
  * Réutilisabilité du code 
  * Développement multiplateforme


## Choix, description précise et justification
Pour la réalisation de ce projet, nous avons décidé d'utiliser le langage de programmation Java ceci pour plusieurs raisons :
 
  * il a une large communauté; ce qui nous permet d'avoir de l'aide en cas de problème et nous évitera de réinventer la roue
  * il est très documenté 
  * c'est un langage de programmation très lisible et compréhensible
  * d'après nos recherche, il est surtout le plus utilisé pour le développement d'application mobile
  * Développement Android officiel

  ### Sources
1. [15 meilleurs langages de programmation d'app mobile](https://www.spinxdigital.com/blog/mobile-app-development-languages)
2. [Créer une application mobile](https://fr.goodbarber.com/creer-app/7-creer-une-application-mobile-avec-java/#pourquoi-java-est-il-le-langage-le-plus-utilise-pour-creer-une-appli)
3. [React native](https://www.netguru.com/glossary/react-native)
4. [Quelle langage choisir pour une application mobile](https://www.codeur.com/blog/choix-langage-developpement-application-mobile/)

## Type d'application

  ### Application mobile Hybride
Dans le monde des applications mobiles, deux systèmes d’exploitation dominent : IOS développé par Apple et le système Android made in Google. Une application hybride est conçue pour une utilisation sur toutes les plateformes : Android et IOS, sans différence entre les versions. Son développement est rapide et sa gestion est facile : le code source reste unique. Ce qui facilite les futures mises à jour.
Ce type d’application offre une facilité dans la maintenance parce qu’il n’y a qu’une seule version pour plusieurs plateformes. Nous économisons du temps et de l'argent.
Si vous souhaitez lancer rapidement une application, optez pour l’hybride.

  ### Application mobile Native
Une application native est spécifique à une plateforme Android ou iOS. Le langage de programmation est différent : Java pour Android et Swift pour iOS. Elle a l’avantage d’utiliser les fonctionnalités intégrées de l’OS.

## Choix du type d'application
Nous avons décidé de développer une application Native:

L’atout principal des applications natives réside dans la possibilité de créer des notifications push. Une fonctionnalité idéale pour optimiser la stratégie marketing et commerciale !
Les applications natives sont plus performantes, plus sécurisées et offrent une meilleure expérience utilisateur. 
Le seul bémol ? Les applications mobiles natives coûtent plus cher que les hybrides. Il faut en développer une pour chaque plateforme. Ce qui augmente les frais de maintenance dans le cas d’une mise à jour.

Les applications hybrides sont plus lentes parce qu’elles
ne tiennent pas compte de la spécificité de chaque plateforme. 
L’expérience utilisateur s’avère donc basique avec le risque d’avoir un 
serveur constamment surchargé. Mais l’avantage est qu’elle reste 
facile à coder et peu coûteuse.

</details>

# Documentation du frontend

<details>

</details>

# Sécurisation du frontend

<details>

</details>

# Sources

<details>

1. [Astuces pour créer une application mobile](https://www.codeur.com/blog/push-notification-ameliorer-conversions/)
2. [Application hybride](https://www.codeur.com/blog/application-mobile-hybride-ou-native/#:~:text=Une%20application%20native%20est%20sp%C3%A9cifique,av%C3%A8re%20plus%20rapide%20et%20fluide.)
3. [Application mobile](https://www.lafabriquedunet.fr/applications-mobiles/articles/application-mobile-hybride-vs-native/)

</details>