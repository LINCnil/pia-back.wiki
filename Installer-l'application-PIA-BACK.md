# Cloner le répertoire PIA-BACK et installer les gemmes nécessaires

Cloner le répertoire et rentrer dedans :

```
cd ~/ && git clone https://github.com/LINCnil/pia-back.git && sudo mv ~/pia-back /var/www && cd /var/www/pia-back
```
Si nécessaire, vous pouvez écraser la version Ruby avec : `rbenv local x.y.z`

Lancer le bundler pour installer toutes les dépendances : `gem install bundler && bundle install`

### Configurer SECRET_KEY_BASE et RAILS_ENV pour la production :

Éditer le fichier `nano Gemfile` et changer la ligne `gem 'dotenv-rails', groups: [:development, :test]` en `gem 'dotenv-rails'`

Lancer `bundle install`

Puis :

```
echo RAILS_ENV=production >> .env
echo SECRET_KEY_BASE=$(bundle exec rake secret) >> .env
```

Créer un fichier de configuration d'environnement pour le mode production : `nano config/secrets.yml`
Coller dans ce fichier les lignes suivantes :

```
production:
  secret_key_base: <%= ENV["SECRET_KEY_BASE"] %>
```

### Configurer la base de données

Faire une copie du fichier de configuration de la base de données et mettre à jour ce fichier avec votre configuration Postgres
```
cp config/database.example.yml config/database.yml
```

Ouvrir le fichier `nano config/database.yml` et ajouter 'pia' en tant que nom d'utilisateur et son mot de passe dans la section 'production' en bas du fichier


### Jouer les migrations et créer les tables de la base de données

```
RAILS_ENV=production bin/rails db:create
RAILS_ENV=production bin/rails db:migrate
```