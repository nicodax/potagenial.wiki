# Analyse du backend

<details>

# Besoins techniques

Il est nécessaire que les utilisateurs de l’application soient capables d’interagir avec un serveur pour se connecter au hardware du potagenial (caméra, sonde, thermomètre, etc) mais aussi pour pouvoir contacter le support technique ou simplement pour enregistrer et se connecter à leur compte utilisateur.

Suite à cette constatation, deux éléments deviennent essentiels :
* Une API RESTfull pour réceptionner les requêtes HTTP, les traiter, et enfin y répondre. L’avantage de développer un backend fonctionnant sur HTTP est qu’il est alors possible de développer une application web utilisant le même backend.
* Une base de données pour enregistrer les informations relatives aux utilisateurs et à leur potagenial.

# Identification et comparaison des solutions possibles

## API RESTfull

Nous commencerons par étudier la question de l’API RESTfull. La base de données sera traitée plus loin dans cette section.

### Solutions possibles

De nombreux langages différents sont capables de construire une API RESTfull. Nous nous pencherons sur deux possibilités :
* Node.js (et Express) : Node.js est un RTE javascript open-source et cross-plateforme, développé pour étendre l’action de javascript hors du navigateur. Express, lui, est un framework javascript développé pour Node.js. Ces outils sont très populaires car faciles à utiliser, mobile-friendly, cross-plateforme, léger et rapide.
* Python (et Flask) : Python est un langage rapide, productif et facile à lire/comprendre/apprendre. Flask est l’un des meilleurs frameworks pour développer une API avec Python.

### Comparatif
**Performances**

Python et Node.js (javascript) sont des langages interprétés, ils sont donc plus lents que les langages compilés (C ou C++ par exemple).

Node.js est très optimisé et performant. Il utilise un une architecture event loop : les requêtes asynchrone permettent d’exécuter plusieurs requêtes sans être bloqué.

Python, bien que optimisé par des frameworks, est plus lent. Il tourne correctement sur des serveurs mais est moins adapté à des technologies mobiles.

**Evolutivité**

L’évolutivité (scalability en anglais) est la capacité d’une application à servir une grande quantité d’utilisateurs sans perte de performance.

Node.js bénéficie d’une architecture asynchrone single thread, ce qui le rend performant et évolutif.

Python, par défaut, ne supporte pas la programmation asynchrone, et n’est donc pas aussi efficace et évolutif que Node.js. Cependant, Python contient différents outils permettant d’établir cette évolutivité facilement ([asyncio](https://docs.python.org/3/library/asyncio.html)).

**Projets**

Node.js n’est pas recommandé pour des gros projets, contrairement à Python qui est approprié pour de nombreux projets différents (il s’agit d’un langage de programmation, contrairement à javascript).

**Extensibilité & Gestion des erreurs**

Autant Node.js que Python sont améliorés et optimisés par de nombreux frameworks.

Node.js est efficace dans sa gestion des erreurs, mais Python est plus rapide et précis pour les identifier.

**Librairies**

Les packages et librairies de Node.js sont gérés par NPM (Node Package Manager). Ce dernier est facile à utiliser et bien documenté.

Les packages et librairies de Python sont gérées par PIP (Pip Installs Pythons). Ce dernier est tout aussi facile à utiliser et adéquatement documenté que NPM.

**Syntaxe et facilité d'utilisation**

La communauté Node.js est vaste et active, il est donc aisé de trouver des réponses à ses questions sur les forums (Stackoverflow, notamment).

La communauté Python, langage open-source, est plus mature que celle de Node.js et jouit de nombreux contributeurs.

Tous deux sont facile à prendre en main et il est simple de trouver de l’aide sur internet.

### Choix, description précise et justification

Les deux possibilités semblent plus ou moins équivalentes.

Nous avons décidé d'opter pour la solution Node.js. En effet, celle-ci nous est déjà familière.

De plus, Node.js a un léger avantage par rapport à Python : il prend en charge, de façon native, les requêtes asynchrones. Ceci permettra au serveur backend de ne pas perdre de temps à attendre entre deux requêtes, nous gagneront ainsi en rapidité.

## Base de données

### Solutions possibles

En ce qui concerne le type de base de données, trois grandes catégories existent :
* Base de données relationnelle (SQL) : par exemple MySQ.
* Base de données non relationnelle (noSQL) : par exemple MongoDB.
* Base de données hybride : par exemple PostgreSQL.

### Comparatif

**SQL**

Les bases de données SQL sont bien établies, stables et fiables. Elles jouissent de nombreux frameworks et outils différents.

Les données sont rigides, bien structurées et bien définies, ce qui garantit moins d’erreurs dans les relations. Toutefois, cette rigidité rend leur évolutivité plus complexe.

**noSQL**

Ces bases de données ne contiennent pas de tables ou de format rigide, elles sont donc beaucoup plus évolutives, mais il est facile de s’y perdre en cas de larges bases de données.

**Bases de données hybrides**

Le support et la popularité de ce type de base de données est en croissance. Elles sont flexibles assez pour mélanger des données relationnelles avec des données non relationnelles.

### Choix, description précise et justification

Nous avons décidé de sélectionner une base de données SQL classique (serveur MySQL).

Nous avons expérimenté avec MongoDB lors des projets précédents et nous avons envie d'expérimenter maintenant avec des bases de données plus conventionnelles.

Cela nous permettra de mettre en pratique simplement l'administration structurée et rigide de ce type de base de données, largement utilisée aujourd'hui. En effet, peu de données seront enregistrées au sein du serveur MySQL, aussi la tâche ne devrait pas être trop complexe.

Nous sommes conscient que pour un petit nombre de données peu structurées il serait probablement plus adapté de choisir une technologie non-séquentielle, car plus facile à prendre en main. Toutefois, comme énoncé ci-dessus, il nous parait intéressant de privilégier l'apprentissage à l'efficacité dans ce cas.

# Elements à configurer

</details>

# Documentation du backend

<details>

</details>

# Sécurisation du backend

<details>

</details>

# Sources

<details>

1. Rapid API [En ligne] ; s.d. [consulté le 21 septembre 2021]. Disponible : [rapidapi.com](https://rapidapi.com/collection/backend-api)
2. buildfire [En ligne] ; s.d. [consulté le 21 septembre 2021]. Disponible : [buildfire.com](https://buildfire.com/create-restful-api-mobile-app/)
3. Tea M. Savvy [En ligne] ; 23 juillet 2019 [consulté le 21 septembre 2021]. Disponible : [savvyapps.com](https://savvyapps.com/blog/how-to-build-restful-api-mobile-app)
4. Protorix. Medium [En ligne] ; 16 juillet 2019 [consulté le 21 septembre 2021]. Disponible : [medium.com](https://medium.com/@protorix/best-languages-to-develop-restful-apis-2eb8117933fe)
5. nodejs [En ligne] ; s.d. [consulté le 21 septembre 2021]. Disponible : [nodejs.dev](https://nodejs.dev/learn)
6. Section [En ligne] ; 20 août 2020 [consulté le 21 septembre 2021]. Disponible : [section.io](https://www.section.io/engineering-education/node-vs-python/)
7. Retz J. Rapid API [En ligne] ; 23 avril 2021 [consulté le 21 septembre 2021]. Disponible : [rapidapi.com](https://rapidapi.com/blog/how-to-create-a-mobile-app-with-nodejs/)
8. Solanki P. Mind Inventory [En ligne] ; 6 mars 2021 [consulté le 21 septembre 2021]. Disponible : [mindinventory.com](https://www.mindinventory.com/blog/python-vs-node-js/)

</details>