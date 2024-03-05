# Package.json

Le fichier package.json est un fichier de configuration utilisé dans les projets npm (Node Package Manager). Il contient des informations sur le projet, ses dépendances, les scripts à exécuter et d'autres informations nécessaires.

- `name: jflauncher-api` : C'est le nom du projet.
- `version: 1.0.0` : C'est la version actuelle du projet.
- `description: Listing and download modpack version api` : C'est une brève description du projet.
- `main: src/server.ts` : C'est le point d'entrée principal du projet, c'est-à-dire le fichier qui sera exécuté lorsque le projet sera lancé.
- `repository: https://github.com/dragonir44/jflauncher-api` : C'est l'URL du dépôt Git où le code source du projet est hébergé.
- `author: dragonir44` : C'est le nom de l'auteur du projet.
- `license: MIT` : C'est la licence sous laquelle le projet est distribué.
- `private: true` : Cela indique que le projet est privé, ce qui signifie qu'il ne sera pas publié sur le registre npm public.

La section `scripts` contient des commandes à exécuter à partir de la ligne de commande :

- `start`: `node dist/server.js` : Cette commande exécute le fichier server.js situé dans le dossier dist en utilisant Node.js.
- `dev`: `nodemon --exec ts-node src/server.ts --watch src --ext ts` : Cette commande utilise nodemon pour exécuter le fichier server.ts situé dans le dossier src en utilisant ts-node. Elle surveille également les modifications des fichiers avec l'extension .ts dans le dossier src.
- `build`: `tsc -p .` : Cette commande utilise le compilateur TypeScript (tsc) pour compiler le projet en utilisant le fichier de configuration tsconfig.json.

Les sections `dependencies` et `devDependencies` répertorient les dépendances du projet :

- `dependencies` : Ce sont les dépendances nécessaires pour exécuter le projet en production.
- `devDependencies` : Ce sont les dépendances nécessaires pour le développement du projet, telles que les outils de compilation et les outils de test.


# tsconfig.json

- `incremental: true` : Cette option permet d'activer la compilation incrémentielle, ce qui signifie que TypeScript sauvegardera les informations de compilation dans des fichiers .tsbuildinfo. Cela permet une compilation plus rapide en ne recompilant que les fichiers modifiés depuis la dernière compilation.

- `composite: true` : Lorsque cette option est activée, TypeScript prend en compte les références de projet. Cela signifie que vous pouvez diviser votre projet en plusieurs sous-projets et spécifier les dépendances entre eux. Cela permet une compilation plus efficace en ne recompilant que les parties du projet qui ont été modifiées.

- `tsBuildInfoFile: ./.tsbuildinfo` : Cette option spécifie le chemin vers le fichier .tsbuildinfo qui contient les informations de compilation incrémentielle. Par défaut, le fichier est enregistré dans le répertoire du projet.

- `disableSourceOfProjectReferenceRedirect: true` : Lorsque cette option est activée, TypeScript désactive la préférence des fichiers source par rapport aux fichiers de déclaration lors de la résolution des références de projet composite. Cela peut être utile si vous souhaitez utiliser uniquement les fichiers de déclaration pour les références de projet.

- `disableSolutionSearching: true` : Lorsque cette option est activée, TypeScript désactive la recherche de références de projet dans toute la solution lorsque vous modifiez un fichier. Cela peut améliorer les performances lors de l'édition de projets volumineux avec de nombreuses références de projet.

- `disableReferencedProjectLoad: true` : Lorsque cette option est activée, TypeScript réduit le nombre de projets chargés automatiquement. Cela peut améliorer les performances lors de l'ouverture de projets volumineux avec de nombreuses références de projet.