## Installation du système

La façon rapide consiste à faire une installation système sans gestion de version.

Cela peut-être effectué avec la commande suivante :
```
sudo apt-get install ruby ruby-dev
```

Ensuite, se référer à la section "[Vérifier votre version de Ruby](https://github.com/LINCnil/pia-back/wiki/Installer-Ruby#v%C3%A9rifier-votre-version-de-ruby)" de ce chapitre. 

## Ou avec un gestionnaire de version
Si vous avez besoin d'un gestionnaire de version, voici un guide rapide pour installer rbenv (voir : https://github.com/rbenv/rbenv). 
Commencer par cloner le répertoire suivant :

```
git clone https://github.com/rbenv/rbenv.git ~/.rbenv
```

Ajouter ~/.rbenv/bin à votre $PATH pour accéder aux commandes rbenv :

```
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
```

Puis configurer rbenv dans votre shell avec 
```
~/.rbenv/bin/rbenv init
```
, ou juste saisir 
```
echo 'eval "$(rbenv init -)"' >> ~/.bashrc
```

Puis relancer votre shell : 

```
source ~/.bashrc
```

Une fois que rbenv est installé, il a besoin du plugin ruby-build afin de pouvoir installer les versions de Ruby.

Saisir 
```
mkdir -p "$(rbenv root)"/plugins
```

Puis 
```
git clone https://github.com/rbenv/ruby-build.git "$(rbenv root)"/plugins/ruby-build
```

Désormais, vous devez pouvoir saisir la commande 
```
rbenv install -l
```
qui donne la liste des versions disponibles.

Nous recommandons l'installation de la version 3.1.3 ou plus avec la ligne de commande : 
```
rbenv install 3.1.3
```

Après la compilation, vous devez définir la version de ruby comme "globale" :
```
rbenv global 3.1.3
```

## Vérifier votre version de Ruby

Saisir
```
ruby --version
```
pour montrer la version actuellement installée et utilisée.