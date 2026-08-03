# Démarrage en local

## 1. Mise à jour de la conf

Mettre à jour le fichier [application-local.yml](backend/src/main/resources/application-local.yml) pour renseigner:

- les identifiants des clients OAuth2 Google et Github
- le secret pour signer les tokens JWT
- une adresse mail pour identifier l'utilisateur ADMIN

(Cf. la Présentation de la couche sécurité du projet Backend)

Exemple de configuration locale:

```yml
DATASOURCE_URL: jdbc:postgresql://localhost:5433/quizzapp
DATASOURCE_USERNAME: quizzapp
DATASOURCE_PASSWORD: quizzapp
FRONTEND_BASE_URL: http://localhost:3000
BACKEND_BASE_URL: http://localhost:8080/api
GITHUB_CLIENT_ID: votre-client-id-github
GITHUB_CLIENT_SECRET: votre-client-secret-github
GOOGLE_CLIENT_ID: votre-client-id-google
GOOGLE_CLIENT_SECRET: votre-client-secret-google
JWT_SECRET: une-cle-jwt-locale-longue-et-secrete
ADMIN_EMAIL: votre-adresse-email-admin
```

Important:

- Ne jamais mettre les chevrons `<` et `>` autour des valeurs.
- Exemple incorrect: `GOOGLE_CLIENT_ID: <123456.apps.googleusercontent.com>`
- Exemple correct: `GOOGLE_CLIENT_ID: 123456.apps.googleusercontent.com`
- Apres chaque modification de `application-local.yml`, il faut redemarrer le backend.
- Les secrets OAuth et JWT ne doivent pas etre partages publiquement.

## 2. Démarrage de la base de données

```sh
cd database/
docker compose up -d
```

La base PostgreSQL locale est exposee sur le port `5433` de la machine, puis redirigee vers le port `5432` du conteneur Docker.

## 3. Démarrage du projet Backend

```sh
cd backend/
mvn spring-boot:run -Dspring-boot.run.profiles=local
```

## 4. Démarrage du projet Frontend

```sh
cd frontend/
npm ci # Pour télécharger les dépendances du projet frontend. A faire uniquement la première fois.
npm start
```

Le projet est accessible via l'URL: http://localhost:3000

# Configuration OAuth2 Google et GitHub

Cette application utilise OAuth2 pour permettre aux utilisateurs de se connecter avec leur compte Google ou GitHub.

Le fonctionnement general est le suivant:

1. L'utilisateur clique sur `Se connecter avec Google` ou `Se connecter avec Github` dans le frontend.
2. Le frontend redirige l'utilisateur vers le backend Spring Boot.
3. Spring Security redirige l'utilisateur vers Google ou GitHub.
4. Google ou GitHub authentifie l'utilisateur.
5. Google ou GitHub redirige vers le backend sur une URL de callback.
6. Le backend genere un `access_token` JWT et un `refresh_token`.
7. Le backend redirige vers le frontend sur `/oauth2/redirect`.
8. Le frontend stocke l'utilisateur connecte dans le navigateur.

URLs importantes en local:

```text
Frontend:
http://localhost:3000

Backend:
http://localhost:8080/api

Callback Google:
http://localhost:8080/api/login/oauth2/code/google

Callback GitHub:
http://localhost:8080/api/login/oauth2/code/github

Redirection frontend apres connexion:
http://localhost:3000/oauth2/redirect
```

## Configuration Google OAuth2

### 1. Acceder a Google Cloud Console

Aller sur:

```text
https://console.cloud.google.com
```

Choisir ou creer un projet Google Cloud.

Si Google Cloud demande d'activer la MFA, aussi appelee validation en deux etapes, il faut l'activer avant de continuer. Sans MFA, Google peut bloquer l'acces a la console.

Il n'est pas necessaire d'activer l'essai gratuit Google Cloud pour configurer OAuth2 localement.

### 2. Configurer Google Auth Platform

Dans Google Cloud Console, aller dans:

```text
Google Auth Platform
```

Si la plateforme OAuth n'est pas encore configuree, cliquer sur:

```text
Premiers pas
```

Renseigner les informations de branding:

```text
Nom de l'application:
QuizzApp

Adresse e-mail d'assistance utilisateur:
votre adresse Gmail

Cible / Audience:
Externe

Adresse e-mail de contact developpeur:
votre adresse Gmail
```

A la derniere etape, accepter le reglement sur les donnees utilisateur, puis cliquer sur `Creer`.

### 3. Ajouter un utilisateur de test

Dans le menu gauche:

```text
Audience
```

En mode `Test`, seuls les utilisateurs ajoutes comme testeurs peuvent se connecter.

Cliquer sur:

```text
Add users
```

Ajouter l'adresse Gmail qui servira a tester la connexion, par exemple:

```text
votre-adresse@gmail.com
```

Puis enregistrer.

Ne pas publier l'application pour le developpement local. Le mode `Test` suffit.

### 4. Creer le client OAuth Google

Dans le menu gauche:

```text
Clients
```

Cliquer sur:

```text
Creer un client OAuth
```

Renseigner:

```text
Type d'application:
Application Web

Nom:
QuizzApp Local
```

Dans `Origines JavaScript autorisees`, ajouter:

```text
http://localhost:3000
```

Dans `URI de redirection autorises`, ajouter exactement:

```text
http://localhost:8080/api/login/oauth2/code/google
```

Cliquer sur `Creer`.

Google affiche alors:

```text
ID client
Code secret du client
```

Copier ces deux valeurs.

### 5. Ajouter les valeurs Google dans Spring Boot

Dans [application-local.yml](backend/src/main/resources/application-local.yml), remplacer:

```yml
GOOGLE_CLIENT_ID: <google-client-id>
GOOGLE_CLIENT_SECRET: <google-client-secret>
```

par les vraies valeurs:

```yml
GOOGLE_CLIENT_ID: votre-id-client-google.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET: votre-secret-client-google
```

Ne pas mettre de chevrons `<` et `>`.

Redemarrer ensuite le backend:

```sh
cd backend/
mvn spring-boot:run -Dspring-boot.run.profiles=local
```

Tester sur:

```text
http://localhost:3000/login
```

Puis cliquer sur `Se connecter avec Google`.

## Configuration GitHub OAuth2

### 1. Acceder aux parametres developpeur GitHub

Aller sur:

```text
https://github.com/settings/developers
```

Puis aller dans:

```text
OAuth Apps
```

Cliquer sur:

```text
New OAuth App
```

### 2. Creer l'application OAuth GitHub

Renseigner:

```text
Application name:
QuizzApp Local

Homepage URL:
http://localhost:3000

Application description:
Application locale de quiz avec authentification GitHub

Authorization callback URL:
http://localhost:8080/api/login/oauth2/code/github
```

Laisser `Enable Device Flow` decoche.

Cliquer sur:

```text
Register application
```

### 3. Recuperer le Client ID et le Client Secret

GitHub affiche un `Client ID`, par exemple:

```text
0v23...
```

Copier cette valeur.

Ensuite cliquer sur:

```text
Generate a new client secret
```

GitHub peut demander de confirmer le mot de passe ou une validation de securite.

Apres validation, GitHub affiche le `Client Secret`. Il faut le copier immediatement, car GitHub ne l'affiche qu'une seule fois.

### 4. Ajouter les valeurs GitHub dans Spring Boot

Dans [application-local.yml](backend/src/main/resources/application-local.yml), remplacer:

```yml
GITHUB_CLIENT_ID: <github-client-id>
GITHUB_CLIENT_SECRET: <github-client-secret>
```

par les vraies valeurs:

```yml
GITHUB_CLIENT_ID: votre-client-id-github
GITHUB_CLIENT_SECRET: votre-secret-client-github
```

Ne pas mettre de chevrons `<` et `>`.

Redemarrer ensuite le backend:

```sh
cd backend/
mvn spring-boot:run -Dspring-boot.run.profiles=local
```

Tester sur:

```text
http://localhost:3000/login
```

Puis cliquer sur `Se connecter avec Github`.

## Connexion en administrateur

Le role administrateur est determine par l'adresse e-mail configuree dans:

```yml
ADMIN_EMAIL: votre-adresse-email-admin
```

Pour devenir administrateur en local:

1. Mettre dans `ADMIN_EMAIL` la meme adresse e-mail que celle utilisee pour se connecter avec Google ou GitHub.
2. Redemarrer le backend.
3. Se deconnecter puis se reconnecter.

Le backend ajoute alors l'information `admin: true` dans le token JWT de l'utilisateur.

## Erreurs frequentes OAuth2

### Google: `Erreur 401 : invalid_client`

Cause probable:

- `GOOGLE_CLIENT_ID` est faux.
- Les chevrons `<` et `>` ont ete copies dans `application-local.yml`.
- Le backend n'a pas ete redemarre apres modification.

Correction:

```yml
GOOGLE_CLIENT_ID: 1234567890-xxxx.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET: GOCSPX-xxxx
```

### Google: acces bloque ou utilisateur non autorise

Cause probable:

- L'application Google est en mode `Test`.
- Le compte Gmail utilise n'a pas ete ajoute dans `Audience > Utilisateurs tests`.

Correction:

- Ajouter l'adresse Gmail dans les utilisateurs tests.
- Attendre quelques minutes si Google indique que l'application des parametres peut prendre du temps.

### GitHub: page 404 pendant la connexion

Cause probable:

- `GITHUB_CLIENT_ID` est encore egal a `<github-client-id>`.
- Le client GitHub n'existe pas ou l'identifiant est mal copie.

Correction:

- Copier le vrai `Client ID` depuis GitHub.
- Generer et copier le vrai `Client Secret`.
- Redemarrer le backend.

### Spring Boot: port 8080 deja utilise

Cause probable:

- Une ancienne instance backend tourne encore.

Verifier:

```sh
ss -ltnp 'sport = :8080'
```

Arreter l'ancien backend avec `Ctrl + C`, puis relancer.

### PostgreSQL: port 5432 deja utilise

Dans ce projet, PostgreSQL Docker est expose sur le port local `5433` pour eviter les conflits avec un PostgreSQL deja installe sur la machine.

La configuration locale doit donc utiliser:

```yml
DATASOURCE_URL: jdbc:postgresql://localhost:5433/quizzapp
```

# Démarrage dans AWS

## 1. Installer Docker

```sh
ssh -i <ec2-ssh-key> ubuntu@<ec2-host>
# Exécuter le script get-docker.sh qu’on récupère depuis le site get.docker.com
curl -fsSL https://get.docker.com -o get-docker.sh && sh get-docker.sh

# Ajouter l'utilisateur actuel au groupe docker pour éviter de lancer les commandes docker avec sudo
sudo usermod -aG docker $USER

# Mettre à jour les groupes de l'utilisateur actuel pour éviter de se reconnecter
newgrp docker 
```

## 2. Copier les fichiers docker-compose.yml et nginx.http.conf

```sh
scp -i <ec2-ssh-key> aws/docker-compose.yml ubuntu@<ec2-host>:docker-compose.yml
ssh -i <ec2-ssh-key> ubuntu@<ec2-host> "mkdir -p nginx/conf"
scp -i <ec2-ssh-key> aws/nginx.http.conf ubuntu@<ec2-host>:nginx/conf/nginx.http.conf
```

*Le fichier **nginx.http.conf** est à ajouter une fois notre certificat SSL a été généré*

## 3. Démarrer docker-compose et générer le certificat SSL

```sh
ssh -i <ec2-ssh-key> ubuntu@<ec2-host>
docker compose up -d
docker compose run certbot certonly --webroot --webroot-path /var/www/certbot/ -d quizzapp.xyz
sudo ls -al certbot/conf/live/quizzapp.xyz/
```

## 4. Copier le fichier nginx.https.conf

```sh
scp -i <ec2-ssh-key> aws/nginx.https.conf ubuntu@<ec2-host>:nginx/conf/nginx.https.conf
```

## 5. Redémarrer docker-compose

```sh
ssh -i <ec2-ssh-key> ubuntu@<ec2-host>
docker compose restart
```

