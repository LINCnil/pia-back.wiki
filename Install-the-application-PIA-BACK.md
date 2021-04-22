# Clone the PIA-BACK repository and install the necessary gems

`cd ~/ && git clone https://github.com/LINCnil/pia-back.git && sudo mkdir /var/www && sudo mv ~/pia-back /var/www && cd /var/www/pia-back` to clone the repository and cd into its folder.

Overwrite the local ruby version: `rbenv local 2.7.3`

Launch bundler to install all dependencies: `bundle install`