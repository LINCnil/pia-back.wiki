Trouver le chemin vers Ruby avec la commande : `which ruby`

Créer un nouvel VirtualHost :

`sudo nano /etc/apache2/sites-available/pia-back.conf`

Changer _YOUR_DOMAIN_NAME_, _YOUR_EMAIL_SUPPORT_ et _PATH_TO_RUBY_

```
<VirtualHost *:80>
        ServerName _YOUR_DOMAIN_NAME_

        ServerAdmin _YOUR_EMAIL_SUPPORT_
        DocumentRoot /var/www/pia-back/public
        PassengerRuby _PATH_TO_RUBY_
        ErrorLog ${APACHE_LOG_DIR}/error_pia_back.log
        CustomLog ${APACHE_LOG_DIR}/access_pia_back.log combined

        <Directory /var/www/pia-back/public>
            # This relaxes Apache security settings.
            AllowOverride all
            # MultiViews must be turned off.
            Options -MultiViews
            Order allow,deny
            Allow from all
            # Require all granted
            Options Indexes ExecCGI FollowSymLinks
        </Directory>
</VirtualHost>
```

Autoriser et activer ce nouveau site, puis recharger Apache2 :

`sudo a2ensite pia-back && sudo systemctl reload apache2`

Si vous effectuez des modifications sur pia-back, veuillez relancer l'application en suivant la documentation de Passenger https://www.phusionpassenger.com/library/admin/apache/restart_app.html