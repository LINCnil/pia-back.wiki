# Cloner le projet et installer les dépendances

Cloner le projet PIA depuis le répertoire LINCnil :

`
cd ~/ && git clone https://github.com/LINCnil/pia.git
`

Déplacer le dossier à l'intérieur de /var/www :

`sudo mv pia /var/www`

Ensuite, aller dans le dossier `cd /var/www/pia` et saisir `yarn install` pour télécharger les dépendances.

Puis construire la version de production avec :

`cp src/environments/environment.prod.ts.example src/environments/environment.prod.ts && yarn prod`, cette commande créera un dossier **dist/pia**. 