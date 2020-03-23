# Utiliser Docker

## Développement

### Prérequis

- Docker 2.2+ ou dans le détail :
  - Docker Engine : 19.03+
  - Docker Compose 1.25+

### Configuration

Renommer fichier `example.env` en `docker.env` et compléter :

```env
# DEVELOPMENT
DJANGO_DEBUG=1
USE_DOCKER=1

# GLOBAL
DJANGO_ADMIN_URL="admin"
DJANGO_PROJECT_FOLDER="elgeopaso"
DJANGO_SECURE_SSL_REDIRECT=0
DJANGO_SETTINGS_MODULE="elgeopaso.settings.production"
WEB_CONCURRENCY=4

# SECURITY
DJANGO_SECRET_KEY="change_me_with_generated_key"
DJANGO_ALLOWED_HOSTS="localhost, 0.0.0.0, 127.0.0.1"

# EMAIL
REPORT_RECIPIENTS="elpaso@georezo.net,"
SMTP_USER="elpaso@georezo.net"
SMTP_PSWD=

# PostgreSQL
# ------------------------------------------------------------------------------
POSTGRES_HOST=database
POSTGRES_PORT=5432
POSTGRES_DB=elgeopaso-dev
POSTGRES_USER=elgeopaso
POSTGRES_PASSWORD=elgeopaso
DATABASE_URL="postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@${POSTGRES_HOST}:${POSTGRES_PORT}/${POSTGRES_DB}"
```

### Usage

#### Lancer l'application

```shell
docker-compose -f docker-compose.dev.yml up -d
```

Ouvrir le navigateur sur <http://localhost:8000>.

#### Données et analyses de base

Après que l'application soit lancée :

```shell
docker-compose -f docker-compose.dev.yml run --rm webapp sh .deploy/release-tasks.sh
```
