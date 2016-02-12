# Prérequis

Les prérequis pour installer l'API de Madera sont les suivants : un environnement LAMP ou LEMP avec PHP >= 5.5.9, les extensions PHP Mbstring, Mcrypt, MySQL, OpenSSL, PDO, Tokenizer et Composer.

Composer est un gestionnaire de dépendances.

Pour installer composer, exécutez les commandes ci-dessous :

```
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
sudo apt-get install php5-curl
```


# Installation

Une fois que Composer est installé, téléchargez le projet depuis Git via la commande suivante :

* Pour le SSH :

`git clone git@github.com:oarGroupeCesi/madera_api.git`

* Pour le HTTPS :

`git clone https://github.com/oarGroupeCesi/madera_api.git`

Une fois que le projet est téléchargé, un dossier madera_api a été créé. Déplacez vous dedans avec la commande cd :

`cd madera_api/`

## Installez les dépendances du projet via Composer :

`composer install`

## Configuration de l'environnement local :

Le projet est basé sur le framework Laravel. Laravel fournit une gestion multi env via des fichiers. Dans le projet se trouve un fichier .env.example. Exécutez la commande ci-dessous pour copier ce fichier sous le nom .env :

`php -r "copy('.env.example', '.env');"`

C’est le fichier .env qui sera utilisé par Laravel pour configurer votre environnement. Avant de l’éditer il faut générer une clé unique pour notre application. Cela se fait via la commande suivante :

`php artisan key:generate`


Vous pouvez maintenant éditez le fichier .env. Pour cela exécutez la commande qui suit :

`vim .env`

Comme on l’a vu précédemment, ce fichier contient toutes les clés/valeurs qui correspondent à la configuration de votre environnement.

Commençons par associer une valeur aux 6 clés qui n’en ont pas :
* JWT_SECRET=madera_api

Vous pouvez changer les valeurs des autres clés à votre guise.

## Installation de la base de données :

En ce qui concerne la base de données, si vous souhaitez conserver la configuration par défaut, voici les commandes par défaut pour créer l’utilisateur et la base de données qui correspondent :

```
CREATE USER 'maderaapi'@'localhost' IDENTIFIED BY 'm4d3r4!';
CREATE DATABASE IF NOT EXISTS `maderaapi` DEFAULT CHARACTER SET `utf8` COLLATE `utf8_unicode_ci`;
GRANT ALL ON `maderaapi`.* TO 'maderaapi'@'localhost';
```

Maintenant que votre environnement est configuré, il faut créer la structure de la base de données et lui ajouter les données de base :

`php artisan migrate --seed`

## Lancement du projet :

Avant de démarrer le projet, ajoutez la ligne **127.0.0.1 madera.local** dans votre fichier **/etc/hosts**.

Il est temps de de démarrer le projet. Laravel fournit un serveur Web léger. Exécutez la commande ci-dessous :

`php artisan serve --host=127.0.0.1`

Dans votre navigateur, allez sur l’URL suivante : http://madera.local:8000/

L’utilisateur par défaut est le suivant :

* Adresse e-mail : administrator@madera.local
* Mot de passe : admin