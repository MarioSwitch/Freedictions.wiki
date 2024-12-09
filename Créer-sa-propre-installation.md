Cette page indique la démarche permettant d'installer une instance de _Freedictions_ sur votre serveur.

# Pré-requis
- Serveur Web (`Apache` ou `nginx`) pouvant exécuter `PHP`
- Logiciel de gestion de bases de données `MySQL` / `MariaDB`
- `RewriteRules` fonctionnelles 

_Testé avec PHP x.xx.xx et MariaDB x.xx.xx. Peut toutefois fonctionner avec des versions plus anciennes et/ou plus récentes._

# Étape ?/? : Configuration de votre installation
## Fichier ``config.php``
Pour que votre installation soit fonctionnelle, vous devez déclarer un certain nombre de constantes de configuration dans un fichier nommé ``config.php`` situé à la racine du projet.

- Toutes les constantes commençant par ``CONFIG_DATABASE`` servent à la connexion à la base de données. Modifiez ces paramètres afin de les faire correspondre à votre installation.

Voici un exemple type de fichier :
```php
<?php
// Configuration de la connexion à la base de données
const CONFIG_DATABASE_HOST = "localhost"; // Adresse du serveur de la base de données
const CONFIG_DATABASE_NAME = "predictions"; // Nom de la base de données
const CONFIG_DATABASE_USER = "root"; // Nom d'un utilisateur MariaDB/MySQL ayant accès à la base de données
const CONFIG_DATABASE_PASSWORD = ""; // Mot de passe de cet utilisateur

// Autres configurations
const CONFIG_COOKIES_EXPIRATION = 30*24*60*60; // Durée de validité des cookies (connexion et paramètres) sans navigation sur le site de la part de l'utilisateur (en secondes).
const CONFIG_PATH = "/v3"; // Répertoire où se situe le site sur le serveur web (par rapport à « /var/www/html » ou à « C:\xampp\htdocs » par exemple), SANS « / » ou « \ » final ! Il peut être vide.
```

## Autres configurations
N'oubliez pas de mettre à jour la ligne 2 du fichier ``.htaccess`` (« ``RewriteBase /v3/`` »), en remplaçant « ``/v3/`` » par le répertoire où se situe votre installation. Il s'agit normalement du même chemin que la constante ``CONFIG_PATH``, à l'exception de l'ajout du « / » ou « \ » final.
