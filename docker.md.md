# Utiliser Docker

## Développement

### Prérequis

- Docker 2.2+ ou dans le détail :
  - Docker Engine : 19.03+ 
  - Docker Compose 1.25+ 

### Configuration

> TO DOC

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
