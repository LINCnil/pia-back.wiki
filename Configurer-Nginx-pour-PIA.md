Créer un nouveau fichier dans /etc/nginx/sites-available :

```
sudo nano /etc/nginx/sites-available/pia
```

Puis saisir dedans :

```
server {
        root /var/www/pia/dist/pia-angular;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.nginx-debian.html;

        server_name _NOM_DE_VOTRE_DOMAINE_;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }
}
```

Activer ce nouveau site :

```
sudo ln -s /etc/nginx/sites-available/pia /etc/nginx/sites-enabled/pia
```

Relancer Nginx:

```
sudo systemctl reload nginx
```