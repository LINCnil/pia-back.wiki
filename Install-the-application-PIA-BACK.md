# Clone the PIA-BACK repository and install the necessary gems

Clone the repository and `cd` into its folder:

```
cd ~/ && git clone https://github.com/LINCnil/pia-back.git && sudo mkdir /var/www && sudo mv ~/pia-back /var/www && cd /var/www/pia-back
```

If needed you can overwrite thee ruby veresion with: `rbenv local x.y.z`

Launch bundler to install all dependencies: `bundle install`

### Configure SECRET_KEY_BASE and RAILS_ENV production:

Edit the file `nano Gemfile` and change the line `gem 'dotenv-rails', groups: [:development, :test]` to `gem 'dotenv-rails'`

Run `bundle install`

Then:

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

### Configuring the database engine

Make a working copy of application and database config yaml files and update this file with your postgres configuration
```
cd /var/www/pia-back
cp config/database.example.yml config/database.yml
```

Open the file `nano pia-back/config/database.yml` and add 'pia' as username and its password in the 'production' section at the bottom 


### Run the migrations to create the tables of the database

```
bin/rails db:create
bin/rails db:migrate
```