# DockerFile

Le fichier Dockerfile est utilisé pour créer une image Docker avec TypeScript. 

- `FROM node:21.6-slim:` Cette instruction spécifie l'image de base à utiliser pour construire votre image Docker. Dans ce cas, il utilise l'image node:21.6-slim, qui est une version légère de Node.js.

- `RUN apt update && apt install -y curl;` apt clean: Cette instruction met à jour les packages du système d'exploitation de l'image de base et installe le package curl. Ensuite, elle nettoie le cache des paquets pour réduire la taille de l'image finale.

- `RUN mkdir /app:` Cette instruction crée un répertoire /app à l'intérieur de l'image Docker, qui sera utilisé comme répertoire de travail pour votre application.

- `WORKDIR /app:` Cette instruction définit le répertoire de travail par défaut à /app. Cela signifie que toutes les instructions suivantes seront exécutées dans ce répertoire.

- `RUN mkdir uploads:` Cette instruction crée un répertoire uploads à l'intérieur du répertoire de travail /app. Vous pouvez utiliser ce répertoire pour stocker des fichiers téléchargés ou générés par votre application.

- `COPY ./src ./src:` Cette instruction copie le contenu du répertoire src de votre projet local dans le répertoire src de l'image Docker. Cela inclut généralement les fichiers source de votre application.

- `COPY ./package.json ./package.json:` Cette instruction copie le fichier package.json de votre projet local dans l'image Docker. Le fichier package.json contient les dépendances de votre application.

- `COPY ./tsconfig.json ./tsconfig.json:` Cette instruction copie le fichier tsconfig.json de votre projet local dans l'image Docker. Le fichier tsconfig.json contient la configuration du compilateur TypeScript.

- `COPY ./.env ./.env:` Cette instruction copie le fichier .env de votre projet local dans l'image Docker. Le fichier .env contient les variables d'environnement spécifiques à votre application.

- `EXPOSE 5000:` Cette instruction spécifie que le conteneur Docker écoutera sur le port 5000. Cela ne publie pas réellement le port, mais indique simplement que le conteneur Docker est configuré pour écouter sur ce port.

- `RUN npm install:` Cette instruction exécute la commande npm install à l'intérieur de l'image Docker. Cela installe toutes les dépendances spécifiées dans le fichier package.json de votre application.

- `RUN npm run build:` Cette instruction exécute la commande npm run build à l'intérieur de l'image Docker. Cela compile votre code TypeScript en JavaScript, généralement dans un répertoire dist ou build.

- `CMD ["npm", "start"]:` Cette instruction définit la commande par défaut à exécuter lorsque le conteneur Docker est démarré. Dans ce cas, il exécute la commande npm start, qui est généralement utilisée pour démarrer votre application.

Une fois l'image créée avec ce Dockerfile, vous pouvez l'exécuter pour créer un conteneur Docker qui exécute votre application Node.js avec TypeScript