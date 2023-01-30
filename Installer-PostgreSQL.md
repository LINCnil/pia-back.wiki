# Installer PostgreSQL

Saisir :
```
sudo apt-get -y install postgresql postgresql-contrib
```

Créer un nouvel utilisateur :
```
sudo -u postgres createuser --superuser pia
```

Se connecter et changer le mot de passe pia :
```
sudo -u postgres psql
```
```
\password pia
```
