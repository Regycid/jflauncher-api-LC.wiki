# DockerCompose

Ce fichier `docker-compose.yml` est utilisé pour définir et configurer les services d'une application qui seront exécutés dans des conteneurs Docker. Chaque service est défini sous la clé `services` et peut avoir des propriétés spécifiques telles que `container_name`, `image`, `environment`, `restart`, `depends_on`, `healthcheck`, `ports`, et `volumes`.

Dans cet exemple, nous avons trois services définis : `api`, `proxy`, et `portainer`.

Le service `api` est configuré comme suit :
- `container_name` définit le nom du conteneur en tant que "jfl-api".
- `image` spécifie l'image Docker utilisée pour exécuter le service, dans ce cas "dragonir/jfl-api:v1.0.2".
- `environment` définit les variables d'environnement pour le service, ici "TZ=Europe/Paris".
- `restart` indique comment le conteneur doit être redémarré en cas d'échec, dans ce cas "unless-stopped" signifie qu'il sera redémarré sauf s'il est explicitement arrêté.
- `depends_on` spécifie les dépendances du service, ici le service `proxy` doit être en état de santé pour que le service `api` puisse démarrer.
- `healthcheck` définit les paramètres de vérification de l'état de santé du service, tels que la commande de test, l'intervalle de vérification, le délai d'attente, le nombre de tentatives, et la période de démarrage.
- `ports` mappe les ports du conteneur sur les ports de la machine hôte, ici le port 5000 du conteneur est mappé sur le port 5000 de la machine hôte.
- `volumes` monte des volumes dans le conteneur, ici le volume "repo" est monté dans le répertoire "/app/repo" du conteneur.

Le service `proxy` est configuré comme suit :
- `image` spécifie l'image Docker utilisée pour exécuter le service, dans ce cas "jc21/nginx-proxy-manager:2".
- `restart` indique comment le conteneur doit être redémarré en cas d'échec, dans ce cas "unless-stopped" signifie qu'il sera redémarré sauf s'il est explicitement arrêté.
- `depends_on` spécifie les dépendances du service, ici le service `portainer` doit être en état de santé pour que le service `proxy` puisse démarrer.
- `ports` mappe les ports du conteneur sur les ports de la machine hôte, ici les ports 80, 443 et 81 du conteneur sont mappés respectivement sur les ports 80, 443 et 81 de la machine hôte.
- `healthcheck` définit les paramètres de vérification de l'état de santé du service, tels que la commande de test, l'intervalle de vérification, le délai d'attente, le nombre de tentatives, et la période de démarrage.
- `volumes` monte des volumes dans le conteneur, ici les volumes "proxy-data" et "proxy-certs" sont montés dans les répertoires "/data" et "/etc/letsencrypt" du conteneur respectivement.

Le service `portainer` est configuré comme suit :
- `image` spécifie l'image Docker utilisée pour exécuter le service, dans ce cas "portainer/portainer-ce:linux-amd64".
- `restart` indique comment le conteneur doit être redémarré en cas d'échec, dans ce cas "always" signifie qu'il sera toujours redémarré.
- `container_name` définit le nom du conteneur en tant que "portainer".
- `ports` mappe les ports du conteneur sur les ports de la machine hôte, ici les ports 9000 et 9443 du conteneur sont mappés respectivement sur les ports 9000 et 9443 de la machine hôte.
- `volumes` monte des volumes dans le conteneur, ici le volume "/var/run/docker.sock" est monté dans le répertoire "/var/run/docker.sock" du conteneur, ce qui permet au conteneur d'accéder au socket Docker, et le volume "portainer_data" est monté dans le répertoire "/data" du conteneur.

Enfin, les volumes sont définis sous la clé `volumes` et peuvent être utilisés pour stocker des données persistantes utilisées par les services.

Cela permet de déployer et d'exécuter ces services en utilisant Docker Compose, en s'assurant que les dépendances sont respectées et que les services sont configurés correctement.