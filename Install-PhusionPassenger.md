# Process to PhusionPassenger install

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

### Enable Passenger Apache module
```
sudo a2enmod passenger
sudo systemctl restart apache2
```

Then check installation (choose "apache")
```
sudo /usr/bin/passenger-config validate-install
```

If everything is green, you can move to the next steps.