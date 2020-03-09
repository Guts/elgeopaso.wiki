# Git Flow

## Branches

- `master` :
  - correspond à la pré-production
  - aucun commit ne peut être poussé directement

- `develop` :
  - correspond à la plateforme de développement
  - déployée sur Heroku

## Déploiement

### Depuis le serveur de production

#### Configuration initiale de Git

1. S'ajouter aux utilisateurs

    ```bash
    sudo adduser geotribu users
    ```

2. Générer une paire de clés SSH :

    ```bash
    # s'ajouter aux utilisateurs
    ssh-keygen -f ~/.ssh/git_elgeopaso_rsa -t rsa -b 4096 -C "elpaso@georezo.net"
    ```

3. Ajouter la clé publique dans la partie **Deploy keys** du dépôt en lecture seule : <https://github.com/Guts/elgeopaso/settings/keys>.

> Voir la documentation officielle de GitHub : <https://developer.github.com/v3/guides/managing-deploy-keys/#deploy-keys>

#### Configurer le dossier de destination

On utilise le fork du [script de François Romain](https://gist.github.com/francoisromain/58cabf43c2977e48ef0804848dee46c3) :

```bash
# récupérer le script
mkdir ~/scripts
cd ~/scripts
git clone git@gist.github.com:36672e8730244764b4a047f6584bd66d.git git-flow-deploy

# créer les dossiers requis
sudo mkdir -p /srv/tmp/
sudo chgrp -R users /srv/tmp/
sudo chmod g+w /srv/tmp/

sudo mkdir -p /srv/www/
sudo chgrp -R users /srv/www/
sudo chmod g+w /srv/www/
```

> Voir son billet de blog : <https://medium.com/@francoisromain/vps-deploy-with-git-fea605f1303b>

#### Cloner

```bash
# branche de développement
git clone --branch develop git@github.com:Guts/elgeopaso.git /var/www/elgeopaso/development

# branche principale = préproduction
git clone --branch master git@github.com:Guts/elgeopaso.git /var/www/elgeopaso/preproduction

# dernier commit étiqueté (tag) = productio
git clone --branch develop git@github.com:Guts/elgeopaso.git /var/www/elgeopaso/production
```

### Depuis la machine locale

Ajouter le dépôt distant correspondant au serveur :

```powershell
git remote add deploy-preproduction ssh://geotribu@elgeopaso.georezo.net/srv/git/elgeopaso.git/
```

Pour publier :

```powershell
git push deploy-preproduction master
```
