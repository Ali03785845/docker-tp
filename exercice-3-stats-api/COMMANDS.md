# Construction version 1.0.0

docker build -t ali320/stats-api:1.0.0 .

# Lancement du conteneur

docker run -p 5002:5000 ali320/stats-api:1.0.0

# Test endpoint stats

curl -X POST http://localhost:5002/api/stats \
-H "Content-Type: application/json" \
-d '{"numbers":[1,2,3,4,5]}'

# Publication version 1.0.0

docker push ali320/stats-api:1.0.0

# Construction version 2.0.0

docker build -t ali320/stats-api:2.0.0 .

# Lancement du conteneur

docker run -p 5003:5000 ali320/stats-api:2.0.0

# Test endpoint stats

curl -X POST http://localhost:5003/api/stats \
-H "Content-Type: application/json" \
-d '{"numbers":[1,2,3,4,5]}'

# Test endpoint median

curl -X POST http://localhost:5003/api/stats/median \
-H "Content-Type: application/json" \
-d '{"numbers":[1,2,3,4,5]}'

# Publication version 2.0.0

docker push ali320/stats-api:2.0.0

# Création du tag latest

docker tag ali320/stats-api:2.0.0 ali320/stats-api:latest

# Publication latest

docker push ali320/stats-api:latest

# Vérification des images

docker images | grep stats-api
Réponses aux questions – Exercice 3

1. Quelle est la différence de taille entre 1.0.0 et 2.0.0 ?

L’image 2.0.0 est plus légère que 1.0.0 grâce à l’utilisation d’un multistage build.
Le premier stage sert à installer les dépendances et effectuer les étapes de build, tandis que l’image finale ne contient que les fichiers nécessaires à l’exécution de l’application.

⸻

2. Pourquoi pytest ne doit pas rester dans l’image de production ?

pytest est un outil utilisé uniquement pour les tests pendant le développement.
Le garder dans l’image de production augmenterait la taille de l’image et introduirait des dépendances inutiles.
Il est préférable de garder une image de production la plus légère et sécurisée possible.

⸻

3. Comment récupérer explicitement la version 1.0.0 depuis Docker Hub ?

Pour récupérer une version spécifique d’une image depuis Docker Hub, on utilise :
docker pull ali320/stats-api:1.0.0
Cette commande télécharge exactement la version 1.0.0 de l’image.