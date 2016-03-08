# Réinstallation de la base de données

Si vous souhaitez nettoyer votre base de données et relancer tous les contenus générés automatiquement vous devez exécuter cette commande : 

```
php artisan migrate:refresh --seed
```

**ATTENTION** : il se peut que composer vous renvoie une erreur quand une nouvelle classe a été générée, si c'est le cas il faudra exécuter cette commande avant :

```
composer dump-autoload
```