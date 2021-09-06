#### Pour un serveur Nginx

Trouver le chemin vers Ruby avec la commande : `which ruby`

Créer un fichier de configuration :
```
sudo nano /etc/nginx/sites-available/pia-back
```

```
server {
    listen 80;
    server_name _YOUR_DOMAIN_NAME_;

    # Tell Nginx and Passenger where your app's 'public' directory is
    root /var/www/pia-back;

    # Turn on Passenger
    passenger_enabled on;
    passenger_ruby _PATH_TO_RUBY_;
}
```

Autoriser et activer ce nouveau site :

```
sudo ln -s /etc/nginx/sites-available/pia-back /etc/nginx/sites-enabled/pia-back
sudo systemctl reload nginx
```