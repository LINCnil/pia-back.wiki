Créer un nouveau VirtualHost:

`sudo nano /etc/apache2/sites-available/pia.conf`

Et y copier dedans :

```
<VirtualHost *:80>
        ServerName _LE_NOM_DE_VOTRE_DOMAINE_

        ServerAdmin _VOTRE_EMAIL_DE_SUPPORT_
        DocumentRoot /var/www/pia/dist/pia
        ErrorLog ${APACHE_LOG_DIR}/error_pia.log
        CustomLog ${APACHE_LOG_DIR}/access_pia.log combined

        <Directory /var/www/pia/dist/pia>
                Allow from all
                Options -MultiViews
        </Directory>
</VirtualHost>
```

Autoriser et activer ce nouveau site :

`sudo a2ensite pia && sudo systemctl reload apache2`