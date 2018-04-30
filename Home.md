# Divers

Pour savoir où est placé le php.ini utilisé par la machine :
```
php -r 'phpinfo();' | grep 'php.ini'
```

Pour connaître la valeur de memory_limit du php.ini :
```
php -r "echo ini_get('memory_limit').PHP_EOL;"
```

# Doctrine

Créer une entité :
```
php bin/console generate:doctrine:entity
```

Vérifier que notre BDD est à jour :
```
php bin/console doctrine:schema:validate
```

Mettre à jour la BDD avec Doctrine :
```
php bin/console doctrine:schema:update --dump-sql --force
```

# Symfony

Connaître les routes utilisées :
```
php bin/console debug:router
```

Créer un bundle
```
php bin/console generate:bundle

// Si erreur, éditer le composer.json comme suit :
"": "src/"

// Puis re-générer l'autoload :
composer dump-autoload
```


# Elasticsearch

Indéxer les données :
```
php bin/console fos:elastica:populate
```