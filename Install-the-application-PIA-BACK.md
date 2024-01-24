### Clone the `pia-back` repository

Clone the repository and `cd` into its folder:

```
cd ~/ && git clone https://github.com/LINCnil/pia-back.git && sudo mv ~/pia-back /var/www && cd /var/www/pia-back
```

### Create and fill the database.yml file

Make a copy of the example database config yaml file:
```
cp config/database.example.yml config/database.yml
```

Open the file (ex: `nano config/database.yml`) and fill the fields `username` and `password` for each environment with the PostgreSQL username and password created in the step [Install PostgreSQL](https://github.com/LINCnil/pia-back/wiki/Install-PostgreSQL).

### Install all dependencies

If needed you can overwrite the ruby version with: `rbenv local x.y.z`

Launch bundler to install all dependencies: `bundle install`

### Configure SECRET_KEY_BASE and RAILS_ENV production:

```
echo RAILS_ENV=production >> .env
echo SECRET_KEY_BASE=$(bundle exec rake secret) >> .env
```

Create an environment configuration file for production mode: `nano config/secrets.yml`

Paste into this file:

```
production:
  secret_key_base: <%= ENV["SECRET_KEY_BASE"] %>
```

### Run the migrations to create the tables of the database

```
RAILS_ENV=production bin/rails db:create
RAILS_ENV=production bin/rails db:migrate
```