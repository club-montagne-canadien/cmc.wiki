La documentation suivante présume que vous [êtes déjà  connectés au site Internet du CMC](https://github.com/club-montagne-canadien/cmc/wiki/Se-connecter-au-site-du-CMC) et que vous avez les privilèges requis pour éditer les contenus qui apparaissent dans le calendrier des événements du club. Les utilisateurs du site touchés par cette documentation sont les éditeurs principaux et animateurs de sorties responsables du calendrier (rôle communications).

Le calendrier des événements du CMC a une adresse unique pour chaque type d'activité proposée :

* [Raquette](http://clubmontagnecanadien.qc.ca/calendrier-raquette-de-montagne)
* [Ski nordique](http://clubmontagnecanadien.qc.ca/calendrier-ski-nordique)
* [Randonnée pédestre](http://clubmontagnecanadien.qc.ca/calendrier-randonnee-pedestre)
* [Entretien de sentiers](http://clubmontagnecanadien.qc.ca/calendrier-entretien-des-sentiers)

C'est depuis cette interface que vous serez en mesure de faire un état des lieux et de consulter le calendrier public, tel que le voient les membres du club. Nuance importante, le calendrier est complètement public et visible par tous, seuls les informations de contact des animateurs sont restreintes aux membres actifs du club. Pour accéder à ces détails, il faut être authentifié dans le site. (Voir la rubrique [connexion au site](https://github.com/club-montagne-canadien/cmc/wiki/Se-connecter-au-site-du-CMC).)

## Ajouter un nouvel événement au calendrier

* Rendez-vous à la [console de gestion des contenus](http://clubmontagnecanadien.qc.ca/admin/content) et sélectionnez le premier lien, « [Ajouter du contenu](http://clubmontagnecanadien.qc.ca/node/add) ».
* Informez le champ titre adéquatement, c'est lui quei sera en vedette dans le calendrier des événements, il est donc obligatoire, ce que dénote l'astérisque à côté de la zone de saisie.
* Fixez la date de l'événement à l'aide du sélecteur de date.
* Décrivez la sortie en vos mots. Seul du texte brut, sans formatage, peut être saisi dans ce champ. Les retours de chariot et saut de ligne sont pris en compte. 
* Informez les champs Lieux de randonnée, Kilométrage, Dénivelé, Niveau de difficulté selon les cotes et normes du club, propres à chaque activité.
* Informez le champ « numéro de téléphone ». C'est à ce numéro que les membres intéressés par la sortie pourront contacter l'animateur. Ce champ n'est visible qu'aux membres connectés au site.
* Informez le champ « sortie proposée par » . Il s'agit du nom de l'animateur responsable de la sortie. Ce champ n'est visible qu'aux membres connectés au site.
* Finalement, sélectionner le type d'activité. C'est cette sélection qui déterminera si une sortie apparaît dans le calendrier raquette ou ski, par exemple. Ce champ est obligatoire.

### Valider et publier le contenu

* Appuyez sur le bouton au libellé « Aperçu » en bas de page. Inspectez le contenu et apportez les modification souhaitées. 
* Appuyez sur le bouton « Enregistrer » afin de publier votre sortie, qui apparaîtra au calendrier du type d'activité sélectionnée.



## Console de gestion des contenus

La rubrique contenus, dans les menus d'administration de Drupal vous mène  la liste complète des contenus du site. Il est possible que vous ne disposiez pas de droits pour éditer et modifier tous les éléments de contenu du site, mais vous pourrez les voir, à tout le moins, depuis cette interface. Les droits sont attribués par type de contenus.

Pour se rendre à cette interface de gestion, rendez-vous à [admin/content](http://clubmontagnecanadien.qc.ca/admin/content), en cliquant sur le lien « Contenu » dans le menu d'administration.

### Ajouter des contenus

Cliquez sur le lien « [Ajouter du contenu](http://clubmontagnecanadien.qc.ca/node/add) », tout en haut de cette interface. L'écran suivant vous offrira de choisir parmi les types de contenus auxquels vous avez accès. Dans notre cas, ce qui nous intéresse est le type « [Calendrier des activités](http://clubmontagnecanadien.qc.ca/node/add/event-calendar) ».

### Filtrer les contenus par type
L'interface principale de gestion des contenus de Drupal contient trois menus déroulant d'action.
* Statut
* Type
* Langue

Nous cherchons, dans ce cas, à éditer des contenus de type « Calendrier des activités », c'est à dire à filtre la liste des contenus pour ne monter que les contenus qui répondent à ces critères, dans le cas où l'on souhaite obtenir la liste de tous les contenus disponibles dans le site.

**Notes au sujet des autres filtres**

* Un contenu non publié ne sera pas visible aux visiteurs du site, seulement aux administrateurs.
* Les contenus indépendants de la langue, ou « Langage neutre » ne sont pas utiles pour les contenus affichés publiquement, seuls les contenus  de langue française sont à considérer.
* L'affectation de la langue est automatique pour les événements du calendrier.




### Trier les contenus par date de modification



### Liens externes
* [Drupal concepts](https://drupal.org/documentation/concepts)