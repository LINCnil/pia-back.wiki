Welcome to the PIA wiki!

This is a step-by-step install guide on Ubuntu Server version 20.04.1

## 1. Preparing the environment
### Install Git
Type `sudo apt-get install git -y` in your terminal and confirm. We'll need this later to clone into the PIA repository and other necessary elements.

### Before proceeding with the installation of Ruby
* Make sure you have gcc or another C compiler installed. If you don't, run `sudo apt-get install gcc -y`
* Make sure that make is installed, or run `sudo apt-get install make`
* Run `sudo apt-get install autoconf bison build-essential libssl-dev libyaml-dev libreadline6-dev zlib1g-dev libncurses5-dev libffi-dev libpq-dev -y`. These libraries are needed to install Ruby and the gems necessary for PIA to run.

### Install Ruby

__Solution 1 - System install__

The quick way is to make a system install without version management.

This can be achieved simply with the command `sudo apt-get install ruby ruby-dev` and skip to the next part of this chapter, **Checking your Ruby version**. 

__Solution 2 - with a version manager__

If your needs include version management, here is a short guide to install rbenv
(_see documentation at https://github.com/rbenv/rbenv_):

Start by cloning the following repository:

`git clone https://github.com/rbenv/rbenv.git ~/.rbenv`

Then add the folder to PATH:
* BaSh:
  * `echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile`
* ZSh:
  * `echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.zshrc`
* FiSh:
  * `set -Ux fish_user_paths $HOME/.rbenv/bin $fish_user_paths`

Then setup rbenv in your shell with `~/.rbenv/bin/rbenv init`, or just type `echo 'eval "$(rbenv init -)"' >> ~/.bash_profile`, then restart your shell (or `reboot` or `exec $SHELL`) 

Once rbenv is installed, it needs the ruby-build plugin to be able to install versions of Ruby.

Just type `mkdir -p "$(rbenv root)"/plugins`
then cd into it and clone ruby-build: 
`git clone https://github.com/rbenv/ruby-build.git "$(rbenv root)"/plugins/ruby-build`

You should at this point be able to run the command `rbenv install -l`, which gives a list of versions to choose from. We recommend installing 2.7.0 or higher (`rbenv install 2.7.0`)

Run `rbenv install 2.7.0`, type `ruby -v` and if you get a message stating that the command 'ruby' only exists in a version that is not compatible with the application, make an additional system install via `sudo apt install ruby ruby-dev`.

### Checking your Ruby version

Depending on your installation method:

For a system install type `ruby --version`, if using rbenv you can go `rbenv version`, which shows the version enforced for the current folder, and if you use rvm `rvm current` will give you the information. You can also check the output of `which ruby` to know the exact location of the version(s) you have installed.

**For this app to run, it is recommended to run ruby 2.7.0 or higher**.

## 2.Setting up the application
### Clone the PIA repository and install the necessary gems
Type the command `git clone https://github.com/LINCnil/pia-back.git && cd pia-back` to clone the repository and cd into its folder, 
then do one of the two:
* Open the Gemfile with a text editor such as nano or Vim, and modify the line `ruby '~> 2.6.5'` into `ruby '~> 2.7'`, then save and exit. 
* From the `pia-back` type `sed -i "s/ruby '~> 2.6.5'/ruby '~> 2.7.0'/" Gemfile`

Install the  gem 'bundler' with `gem install bundler`. If you have chosen to make a system install of Ruby without version control, you will have issues with the write permission for /var/lib/gems/2.7.0 and usr/local/bin, and will need to follow a few extra steps:
* `sudo groupadd -f gems`
* `sudo usermod -aG gems $(whoami)`
* `reboot` or restart the shell
* `sudo chown -R :gems /var/lib/gems`
* `sudo chmod -R g+sw /var/lib/gems`
* `sudo chown :gems /usr/local/bin`
* `sudo chmod g+sw /usr/local/bin`
* `gem install bundler`

Installing gems with root privileges/sudo is discouraged _even_ when you know what you're doing; bundling or otherwise installing gems will prompt you for your password if required.
Once the gem 'bundler' is installed correctly, you can run `bundle` from the `pia-back` directory.
### Install Postgresql
To install Postgresql:

`sudo apt install postgresql postgresql-contrib -y`

You can now test-run the application by entering `bin/rails s -b 0.0.0.0 -p 3000` from its root directory, `~/pia-back`. When you see that rails is running, hit `ctrl-C` to exit and `chown -R $(whoami):$(whoami) . ` to have your user own the right privileges. 
### Configuring the database engine
Make a working copy of application and database config yaml files:

* `cp config/database.example.yml config/database.yml && cp config/application.example.yml config/application.yml`
* Go back to `pia-back/` 
* Copy the key from rake secret, manually or by typing: `sed -i "s/__SECRET_KEY_HERE__/$(rake secret)/" config/application.yml`

Proceed to assign a password to the 'postgres' user. Create the user pia: `sudo -u postgres createuser --superuser pia` and assign a password to it when prompted. If you are not, type `sudo -u postgres psql` and `\password pia`, set your password and quit with \q. 

Open the postgresql console now as user 'postgres' by typing `sudo -u postgres psql postgres`, then run `\password postgres`, type your new password for the user 'postgres' and type it again to confirm it.

You can now quit the psql console with the `\q` command.

__Solution 1__

Open the file `pia-back/config/database.yml` and add 'pia' as username and its password in the 'production' section at the bottom 

__Solution 2__

Run the following: `cp config/database.yml config/database.tmp.bckp && head -n -3 config/database.tmp.bckp > config/database.yml && echo -e '  username: pia\n  password: {PASSWORD OF USER PIA}'\n  template: template0' >> config/database.yml && rm -f config/database.tmp.bckp`

cd into pia-back and manually edit the line `gem 'dotenv-rails', groups: [:development, :test]` into `gem 'dotenv-rails'`
or execute this `sed` command to do it automatically:
`sed -i 's/\,\ groups\:\ \[\:development\,\ \:test\]/\ /' Gemfile` and `bundle update`

Navigate back to `pia-back/` and change environment to production :

* `EDITOR="vim -c 'wqa'" RAILS_ENV=production bin/rails credentials:edit`
* `RAILS_ENV=production bin/rails db:create`
* `RAILS_ENV=production bin/rails db:migrate`

Open the file `config/environment/production.rb` in an editor, find the line 
`config.public_file_server.enabled = ENV['RAILS_SERVE_STATIC_FILES'].present?` and change it to `config.public_file_server.enabled = true`. 
Alternatively, you can type: `sed -i "s/ENV\['RAILS_SERVE_STATIC_FILES'\].present?/true/" config/environments/production.rb`

## 3. Configuring the server (apache2 - passenger) and moving the app to `var/www`

### Install Apache2 and Phusion

* `sudo apt-get install apache2 -y`
* `sudo apt-get install -y dirmngr gnupg` 
* `sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 561F9B9CAC40B2F7`
* `sudo apt-get install -y apt-transport-https ca-certificates` 
* `sudo sh -c 'echo deb https://oss-binaries.phusionpassenger.com/apt/passenger focal main > /etc/apt/sources.list.d/passenger.list'`
* `sudo apt-get update`

Install the apache library for Phusion:

* `sudo apt-get install libapache2-mod-passenger -y`
* Enable it with the command `a2enmod passenger`
* Restart the apache2 daemon by typing `sudo apache2ctl restart`
* Verify the passenger installation, running `/usr/bin/passenger-config validate-install` and `/usr/sbin/passenger-memory-stats`.

### Setting up the server
Upgrade with apt and open `/etc/apache2/sites-available/000-default.conf` to set the DocumentRoot line to `"/home/{USER_NAME}/pia-back/public"`, then: 
* add the line `"PassengerRuby"` below with the output of the command `which ruby`, 
* a new line `<Directory /home/{USER_NAME}/pia-back/public>`, 
* a new line `Allow from all`, a new line `Options -MultiViews` 
* a new line `</Directory>`
* save, exit and restart the apache2 daemon with `sudo apache2ctl restart` 

Alternatively, you can do this automatically with bash:

`sudo sed -i "s|/var/www/html|/home/{YOUR_USER_NAME}/pia-back/public\n\tPassengerRuby $(which ruby)\n\t<Directory /home/{YOUR_USER_NAME}/pia-back/public\n\tAllow from all\n\tOptions -MultiViews\n\t</Directory>|" /etc/apache2/sites-available/000-default.conf && sudo apache2ctl restart`

Now you can restart the Apache2 daemon:

`sudo apache2ctl restart`

You can check the outcome of this passage by passing a `ls` command in `/etc/apache2/sites-enabled/`, where you should see a single file `000-default.conf`

* Open `/etc/apache2/envvars` in a text editor
* Find the line `"export APACHE_RUN_USER=www-data"` (~ line 16) and change the username from `"www-data"` to your username, or run the command `sudo sed -i "s/export APACHE_RUN_USER=www-data/export APACHE_RUN_USER=$(whoami)/" /etc/apache2/envvars`
* Then save and exit and restart the apache2 daemon

Now give the permissions for the application folder to the user www-data:
`sudo chown www-data:www-data -R pia-back`, open /etc/apache2/envvars and set the value back to "www-data" and restart the daemon once more.

Open `/etc/apache2/sites-available/000-default.conf` and find again the lines `"DocumentRoot"` and `"<Directory"`, and in both lines change `"/home/{USER_NAME}/pia-back-public"` to `"/var/www/pia-back/public"`.
Once again, restart the apache2 daemon.

Install cURL if it's not already installed, and execute :

`curl 127.0.0.1`

Move the directory of the app to the public directory of apache2:

`cd ~ && mv pia-back/ /var/www/`


Now you can launch the server with the command `rails s`


***


Sources: 
```
https://github.com/rbenv/rbenv
https://www.phusionpassenger.com/docs/advanced_guides/install_and_upgrade/apache/install/oss/focal.html
https://www.phusionpassenger.com/library/walkthroughs/deploy/ruby/aws/nginx/oss/bionic/deploy_app.html
https://www.phusionpassenger.com/library/deploy/apache/deploy/ruby/
```
