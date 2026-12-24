# Lab 9 Git : Maîtriser la création d'images Docker avec Dockerfile


Application Python Flask (`application.py`, routes `/` et `/health`) packagée avec `Dockerfile` optimisé (ordre des couches pour le cache pip, suppression du cache) et `.dockerignore`.

## Commandes principales

```bash
docker build -t ma-application:1.0 .
docker run -d -p 8080:5000 --name mon-conteneur ma-application:1.0
```

## Captures d'écran d'exécution

<img width="983" height="399" alt="01-app-flask-routes" src="https://github.com/user-attachments/assets/d55c9b21-7dfb-4f55-a768-d46c9df2ef39" />
<img width="983" height="399" alt="03-build-tag-et-logs" src="https://github.com/user-attachments/assets/c1f1e5b1-ae36-432b-858c-51420aac55c4" />
<img width="983" height="399" alt="02-dockerfile-optimise" src="https://github.com/user-attachments/assets/7686a77d-2b55-44e8-95b6-0e79c21d9483" />
