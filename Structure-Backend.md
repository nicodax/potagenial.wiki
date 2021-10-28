Tous les fichiers associés aux configurations backend sont trouvés dans le dossier "backend" situé dans le root de notre projet.

```
├── docker-compose.yml
├── index.js
├── package-lock.json
├── package.json
├── src
│   ├── controllers
│   │   └── controllers.js
│   ├── db.js
│   └── routes
│       └── routes.js
└── tables.md
```

Le fichier docker-compose permet l'automatisation du déploiement de la BDD par le biais de docker.

Le fichier index.js correspond au point d'entrée du serveur Express.js.

Les fichiers package*.json correspondent aux informations propres au projet Node.js.

Le dossier "src" contient les différentes routes de l'API, ainsi que leurs controllers. De plus, le script de connection à la BDD s'y trouve également.

Pour finir, le fichier tables.md correspond à l'ensembles des commandes SQL DDL & DML.

Un fichier ".env" est situé à ce niveau dans les dossiers du VPS. Celui-ci contient les variables sensibles (que nous ne désirons pas divulguer sur GitHub)