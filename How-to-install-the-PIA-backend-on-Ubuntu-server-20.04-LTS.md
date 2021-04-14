Welcome to the pia wiki!

This is a step-by-step install guide on Ubuntu Server version 20.04.1

## 1. Preparing the environment

### Install git
Type `sudo apt-get install git -y` in your terminal and confirm. We'll need this later to clone into the PIA repository and other necessary elements.

### Before proceeding with the installation of Ruby:
* make sure you have gcc or another C compiler installed. If you don't, run `sudo apt-get install gcc -y`.
* make sure that make is installed, or run `sudo apt-get install make`
* run `sudo apt-get install autoconf bison build-essential libssl-dev libyaml-dev libreadline6-dev zlib1g-dev libncurses5-dev libffi-dev libpq-dev -y`. These libraries are needed to install Ruby and the gems necessary for PIA to run.

### Install ruby
_You can do this either way according to your needs_
#### 1. __*system install*__
The quick way is to make a system install without version management. This can be achieved simply with the command `sudo apt-get install ruby ruby-dev` and skip to the next part of this chapter, checking your ruby version. 

#### 2. __*with a version manager*__
If your needs include version management, here is a short guide to install rbenv (a more detailed guide can be found at the link below). 
Start by cloning the following repository:
This step is based on the rbenv doc _(see documentation at https://github.com/rbenv/rbenv)_

`git clone https://github.com/rbenv/rbenv.git ~/.rbenv`

then add the folder to PATH.

* BaSh:
  * `echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile`
* ZSh:
  * `echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.zshrc`
* FiSh:
  * `set -Ux fish_user_paths $HOME/.rbenv/bin $fish_user_paths`

Then setup rbenv in your shell with `~/.rbenv/bin/rbenv init`, or just type `echo 'eval "$(rbenv init -)"' >> ~/.bash_profile`, 
**then restart your shell (or `reboot` or `exec $SHELL`) **

Once rbenv is installed, it needs the ruby-build plugin to be able to install versions of Ruby.

Just type `mkdir -p "$(rbenv root)"/plugins`
then 
```git clone https://github.com/rbenv/ruby-build.git "$(rbenv root)"/plugins/ruby-build```


You should at this point be able to run the command `rbenv install -l`, which gives a list of versions to choose from. We recommend installing 2.7.0 or higher (`rbenv install 2.7.0`)


Run `rbenv install 2.7.0`, type `ruby -v` and _if you get a message stating that the command 'ruby' only exists in a version that is not compatible with the application, make an additional system install via `sudo apt install ruby ruby-dev`._

### Checking your Ruby version

Depending on your installation method, for a system install type `ruby --version`, if using rbenv you can go `rbenv version`, which shows the version enforced for the current folder, and if you use rvm `rvm current` will give you the information. You can also check the output of `which ruby` to know the exact location of the version(s) you have installed. For this app to run, it is recommended to run ruby 2.7.0 or higher.

## 2.Setting up the application

### Clone the PIA repository and install the necessary gems
Type the command `git clone https://github.com/LINCnil/pia-back.git && cd pia-back` to clone the repository and cd into its folder, 
then do one of the two

_If you're using rbenv, you must install ruby in 2.6.7 (or higher for this project ), rbenv install 2.6.7_

Install bundler
```
gem install bundler
```

Once the gem 'bundler' is installed correctly, you can run `bundle` from the `pia-back` directory.

### Install postgresql
`sudo apt install postgresql postgresql-contrib -y` to install


Proceed to assign a password to the 'postgres' user. Create the user pia: `sudo -u postgres createuser --superuser pia` and assign a password to it when prompted. If you are not, type `sudo -u postgres psql` and `\password pia`, set your password and quit with \q. 
Open the postgresql console now as user 'postgres' by typing `sudo -u postgres psql postgres`, then run `\password postgres`, type your new password for the user 'postgres' and type it again to confirm it. You can now quit the psql console with the `\q` command.


### Configuring the database engine

Make a working copy of application and database config yaml files and update this file with your postgres configuration
```
cp config/database.example.yml config/database.yml
```

You can then proceed in one of two ways: 
* open the file `pia-back/config/database.yml` and add 'pia' as username and its password in the 'production' section at the bottom 
* run the following: `cp config/database.yml config/database.tmp.bckp && head -n -3 config/database.tmp.bckp > config/database.yml && echo -e '  username: pia\n  password: {PASSWORD OF USER PIA}'\n  template: template0' >> config/database.yml && rm -f config/database.tmp.bckp`

### Configure secret key

This command will output a secret key. Copy that value to your clipboard.
```
bundle exec rake secret
```

Set the environement variable as:
```
secret_key_base=8f7eeac6cfaf97554ea75855c1fef6d199bef3ed05f51ce08835f78937a2e191a8e76c4e7e1d5105b5c49b8c16aec8bb573aea431dee1d9a8c5704a5496ac57a
```

Create a environement configuration file for production mode
```
nano config/secrets.yml
```

config/secret.yml:
```
production:
  secret_key_base: <%=ENV["SECRET_KEY_BASE"]%>
```

### Wake Up the app

```
RAILS_ENV=production 
bin/rails db:create
bundle exec rake db:migrate
```

You can now test-run the application by entering `bin/rails s -b 0.0.0.0 -p 3000` from its root directory, `~/pia-back`.

## 3. Configuring the server (apache2 - passenger) and moving the app to `var/www`
This part is based on the [phusion documentation](https://www.phusionpassenger.com/docs/advanced_guides/install_and_upgrade/apache/install/oss/focal.html)

### Install Apache2 and Phusion

#### First of all, install apache2 with `sudo apt-get install apache2 -y`, 
then the following cryptographic software:
`sudo apt-get install -y dirmngr gnupg` 


#### Process to phusion install
Install our PGP key and add HTTPS support for APT
```
sudo apt-get install -y dirmngr gnupg
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 561F9B9CAC40B2F7
sudo apt-get install -y apt-transport-https ca-certificates
```

Add our APT repository
```
sudo sh -c 'echo deb https://oss-binaries.phusionpassenger.com/apt/passenger focal main > /etc/apt/sources.list.d/passenger.list'
sudo apt-get update
```

Install Passenger + Apache module
```sudo apt-get install -y libapache2-mod-passenger```

#### Enable Passenger Apache module
```
sudo a2enmod passenger
sudo apache2ctl restart
```

Then check installation
```
sudo /usr/bin/passenger-config validate-install
```

Everything is green ? Great !!!

### Setting up the server
**Move the directory of the pia-back app to the public directory of apache2**
```
cd ~ && mv pia-back/ /var/www/
```

#### Open and edit /etc/apache2/sites-available/000-default.conf
*You can add the line "PassengerRuby" below with the output of the command "which ruby"*

```
<VirtualHost *:80>
        ServerName 52.47.124.42
        ServerAdmin webmaster@localhost

        DocumentRoot /var/www/pia/dist/pia
        ErrorDocument 404 /index.html

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined


        Alias /back /var/www/pia-back/public
        <Location /back>
                PassengerBaseURI /back
                PassengerAppRoot /var/www/pia-back
        </Location>
        <Directory /var/www/pia-back/public>
                Allow from all
                Options -MultiViews
        </Directory>
</VirtualHost>
```
**Save, exit and restart the apache2 daemon with `sudo apache2ctl restart`**


Install cURL if it's not already installed, 
And execute `curl 127.0.0.1/back`





