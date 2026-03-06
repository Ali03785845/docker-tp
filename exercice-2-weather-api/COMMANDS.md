# Construction de l'image

docker build -t hello-flask:1.0.0 .

# Vérification de l'image

docker images hello-flask

# Lancement du conteneur

docker run -p 5001:5000 hello-flask:1.0.0

# Vérification de l'application

curl http://localhost:5001

# Création du tag latest

docker tag hello-flask:1.0.0 hello-flask:latest

# Vérification des tags

docker images hello-flask