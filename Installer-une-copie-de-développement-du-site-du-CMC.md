Les instructions pas à pas suivantes présume des choses suivantes, afin d'être fonctionnelles. Si ces conditions ne sont pas satisfaites, l'installation ne pourra être complétée.

* Vous disposez d'un environnement local tel que [DrupalPro](https://drupal.org/project/drupalpro), une image disque de Ubuntu 12.04 LTS préconfigurée pour le développement Drupal local.
* Cette image disque est installée sur votre poste de travail à l'aide de [Virtual Box](https://www.virtualbox.org).
* Vous utilisez les scripts Drush Quickstart dans Drupalpro (Home/Drush add-ons/quickstart). Voir [ce billet](https://drupal.org/node/1917076) pour plus de clarté. C'est eux qui sont responsables des commandes telles que drush quickstart-create(qc).
* Vous êtes minimalement à l'aise avec la ligne de commande dans le terminal.
* Vous avez un compte BitBucket et vous avez été autorisé par un administarteur à cloner le dépôt git du CMC situé à l'adresse [bitbucket.org/cmcwebteam/cmc](https://bitbucket.org/cmcwebteam/cmc).
* Idéalement, vous avez défini vos clés SSH dans votre environnement local de développeemnt et les avez correctement associées à votre compte BitBucket.

## Créer un site vide
Créez un site vide dans votre environnement drupalpro à l'aide de la commade quickstart ou l'équivalent. Dans l'exemple suivant, le nom du site de développement local sera **localdev.clubmontagnecanadien.qc.ca**.

```
$ drush qc --domain=localdev.clubmontagnecanadien.qc.ca
```

Prenez note du nom de la base de données attribué par le script d'installation, dans le terminal, lors du processus d'installation.

```
[...
Creating database: localdevcb905f8  
...]
```
## Nom de la base de données dans le fichier settings

 Ouvrir le le fichier settings.php à l'intérieur du répertoire  ~/websites/localdev.clubmontagnecanadien.qc.ca/sites/default/settings.php et y mettre le nom de la base de données, et remplacer le user par 'root' et l'usager par 'drupalpro' et ajouter le préfixe de base de données : 'prefix' => 'dr1_'. 
 
Le résultat, dans le fichier settings ressemble à ce qui suit.
 
 ```
$databases = array (
  'default' => 
  array (
    'default' => 
    array (
      'database' => 'localdevcb905f8',
      'username' => 'root',
      'password' => 'drupalpro',
      'host' => 'localhost',
      'port' => '',
      'driver' => 'mysql',
      'prefix' => 'dr1_',
    ),
  ),
);
```

Sauvegarder le fichier settings.php hors du répertoire du site web local temporairement.

Supprimer maintenant le répertoire du site.

```
cd ~/websites
rm -R localdev.clubmontagnecanadien.qc.ca
```

## Cloner le dépôt git du projet dans le répertoire websites
```
~/websites$ git clone git@bitbucket.org:cmcwebteam/cmc.git --branch=dev
```

Renommer maintenant le répertoire cloné par git (cmc) au nom du site que nous venons de créer.
```
~/websites$ mv cmc localdev.clubmontagnecanadien.qc.ca
```
## Restaurer le fichier settings.php dans le site
Placer manuellement le fichier settings.php  mis de côté  dans le répertoire `~/websites/localdev.clubmontagnecanadien.qc.ca/sites/default/settings.php`
du site cloné depuis git.

Le fichier settings.php, comme il change dans chaque environnement de travail(dev local, dev, prod), n'est pas versionné et ne voyage pas avec git.

## Vider la base de données

En local, supprimer la base de données de notre nouveau site et la recréer, dans phpmyadmin

* Dans un fureteur, lancer [phpmyadmin](http://localhost/phpmyadmin) dans la VM Drupalpro (identifiants : root | drupalpro).
* Créer à nouveau la base de données,vide, dans phpmyadmin avec les options par défaut 
(localdevcb905f8)

## Acquisition et importation de la BD distante

Prendre une copie de la base de données du site de dev distant et la télécharger en local, à l'aide des options par défaut deu Module Backup and Migrate :
`http://dev.clubmontagnecanadien.qc.ca/admin/config/system/backup_migrate`

En s'assurant que la base de données vierge que nous venons de recréer damns PhPMyAdmin est sélectionnez, choisir l'option 'import' et importer le fichier téléchargé, attendre cla confirmation que le processus s'est déroulé en douceur.

## Permissions, caches, mode maintenance

Dans le Terminal, se rendre dans le site local
```
cd ~/websites/localdev.clubmontagnecanadien.qc.ca/sites/all
```

Réparez les permissions du site
```
drush qf --domain=localdev.clubmontagnecanadien.qc.ca
```

Videz les caches
```
drush cc all
```

Retirez le mode maintenance en local au besoin
```
drush vset maintenance_mode 0
```

## Première connexion au site
Connectez-vous au site avec vos identifiants habituels ou avec l'identifiant du super-administratuer.
[localdev.clubmontagnecanadien.qc.ca/user](http://localdev.clubmontagnecanadien.qc.ca/user)

Changer la couleur du menu d'administration pour votre site de dévelopement local afin de prévenir toute confusion possible, à l'aide du module [Environment Indicators](http://localdev.clubmontagnecanadien.qc.ca/admin/config/development/environment-indicator).


Ajouter une nouvelle couleur pour votre menu d'administration en local et sauvegardez les options, votre menu en haut devrait refléter les changements immédiatement.
Nom: localdev
Nom d'hôte : localdev.clubmontagnecanadien.qc.ca