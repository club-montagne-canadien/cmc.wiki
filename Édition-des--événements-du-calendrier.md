La documentation suivante présume que vous [êtes déjà  connectés au site Internet du CMC](https://github.com/club-montagne-canadien/cmc/wiki/Se-connecter-au-site-du-CMC) et que vous avez les privilèges requis pour éditer les contenus qui apparaissent dans le calendrier des événements du club. Les utilisateurs du site touchés par cette documentation sont les éditeurs principaux et animateurs de sorties responsables du calendrier (rôle communications).

Le calendrier des événements du CMC a une adresse unique pour chaque type d'activité proposée :

* [Raquette](http://clubmontagnecanadien.qc.ca/calendrier-raquette-de-montagne)
* [Ski nordique](http://clubmontagnecanadien.qc.ca/calendrier-ski-nordique)
* [Randonnée pédestre](http://clubmontagnecanadien.qc.ca/calendrier-randonnee-pedestre)
* [Entretien de sentiers](http://clubmontagnecanadien.qc.ca/calendrier-entretien-des-sentiers)

C'est depuis cette interface que vous serez en mesure de faire un état des lieux et de consulter le calendrier public, tel que le voient les membres du club. Nuance importante, le calendrier est complètement public et visible par tous, seules les informations de contact des animateurs sont restreintes aux membres actifs du club. Pour accéder à ces détails, il faut être authentifié dans le site. (Voir la rubrique [connexion au site](https://github.com/club-montagne-canadien/cmc/wiki/Se-connecter-au-site-du-CMC).)

Le détail des événements du calendrier est affiché dans une fenêtre modale, c'est ainsi que les membres et visiteurs anonymes peuvent obtenir les informations détaillées de la sortie.

## Ajouter un nouvel événement au calendrier

* Rendez-vous à la [console de gestion des contenus](http://clubmontagnecanadien.qc.ca/admin/content) et sélectionnez le premier lien, « [Ajouter du contenu](http://clubmontagnecanadien.qc.ca/node/add) ».
* Sur l'écran suivant, sélectionnez le type de contenu , « [Calendrier des événements](http://clubmontagnecanadien.qc.ca/node/add/event-calendar) ».
* Informez le champ titre adéquatement, c'est lui qui sera en vedette dans le calendrier des événements, il est donc obligatoire, ce que dénote l'astérisque à côté de la zone de saisie.
* Fixez la date de l'événement à l'aide du sélecteur de date.
* Décrivez la sortie en vos mots. Seul du texte brut, sans formatage, peut être saisi dans ce champ. Les retours de chariot et saut de ligne sont pris en compte. 
* Informez les champs Lieux de randonnée, Kilométrage, Dénivelé, Niveau de difficulté selon les cotes et normes du club, propres à chaque activité.
* Informez le champ « numéro de téléphone ». C'est à ce numéro que les membres intéressés par la sortie pourront contacter l'animateur. Ce champ n'est visible qu'aux membres connectés au site.
* Informez le champ « sortie proposée par » . Il s'agit du nom de l'animateur responsable de la sortie. Ce champ n'est visible qu'aux membres connectés au site.
* Finalement, sélectionner le type d'activité. C'est cette sélection qui déterminera si une sortie apparaît dans le calendrier raquette ou ski, par exemple. Ce champ est obligatoire.

### Valider et publier le contenu

* Appuyez sur le bouton au libellé « Aperçu » en bas de page. Inspectez le contenu et apportez les modifications souhaitées. 
* Appuyez sur le bouton « Enregistrer » afin de publier votre sortie, qui apparaîtra au calendrier du type d'activité sélectionnée.
* C'est une bonne idée d'aller valider dans le détail l'apparence de notre activité telle qu'elle apparaît dans le calendrier même, dans la fenêtre modale.

[Aperçu de la fenêtre modale de détail d'une activité](https://dl-web.dropbox.com/get/Documentation%20Drupal/cmc-fenetre-modale-detail-activite.png?_subject_uid=285099218&w=AABcCoOqFzOFnnH16ZW_Xgd9QKxUbnTkYDbwjA51vyvrYg)

## Console de gestion des contenus

![Console de gestion des contenus Drupal](https://photos-5.dropbox.com/t/0/AAAX_TTOqZ206EeTRJoTHtpg9VAw64Hfzfbg74nnARPXMw/12/285099218/png/2048x1536/3/1396796400/0/2/cmc-interface-gestion-contenus-globale.png/rZLvntAmrXiw5AfdtqYtp97oE6PYSeOzMtih5IlUMfc)

* [Télécharger/agrandir cette image](https://www.dropbox.com/s/pq1cxb932ligu5y/cmc-interface-gestion-contenus-globale.png) 

La le lien « [Contenu](http://clubmontagnecanadien.qc.ca/admin/content) », dans les menus d'administration de Drupal, vous mène à la liste complète des contenus du site. Il est possible que vous ne disposiez pas de droits pour éditer et modifier tous les éléments de contenu du site, mais vous pourrez les voir, à tout le moins, depuis cette interface. Les droits sont attribués par type de contenus.

Pour se rendre à cette interface de gestion, rendez-vous à [admin/content](http://clubmontagnecanadien.qc.ca/admin/content), en cliquant sur le lien « [Contenu](http://clubmontagnecanadien.qc.ca/admin/content) » dans le menu d'administration.

### Ajouter des contenus

Cliquez sur le lien « [Ajouter du contenu](http://clubmontagnecanadien.qc.ca/node/add) », tout en haut de cette interface. L'écran suivant vous offrira de choisir parmi les types de contenus auxquels vous avez accès. Dans notre cas, ce qui nous intéresse est le type « [Calendrier des activités](http://clubmontagnecanadien.qc.ca/node/add/event-calendar) ».

### Filtrer les contenus par type
L'interface principale de gestion des contenus de Drupal contient trois menus déroulants d'action.
* Statut
* Type
* Langue

Nous cherchons, dans ce cas, à éditer des contenus de type « Calendrier des activités », c'est à dire à filtre la liste des contenus pour ne monter que les contenus qui répondent à ces critères, dans le cas où l'on souhaite obtenir la liste de tous les contenus de type Calendrier des activités disponibles dans le site. Il faut réinitialialiser les filtres de type, dans cette interface, afin d'avoir à nouveau accès à la totalité des contenus du site.

**Notes au sujet des autres filtres**

* Un contenu non publié ne sera pas visible aux visiteurs du site, seulement aux administrateurs.
* Les contenus indépendants de la langue, ou « Langage neutre » ne sont pas utiles pour les contenus affichés publiquement, seuls les contenus  de langue française sont à considérer.
* L'affectation de la langue est automatique pour les événements du calendrier.

### Outils de tri supplémentaires et pagination

Les entêtes des colonnes du tableau de présentation de la liste des contenus du site permettent, lorsque ce sont des hyperliens, de trier à la volée les contenus selon ce critère logique. Le tri par défaut de cette interface est par date de modification décroissante.

L'outil de paginations trouve tous en bas de la liste des contenus, il permet d'accéder aux écrans suivants et de parcourir ainsi la totalité des contenus du site.

### Liens externes
* [Drupal concepts](https://drupal.org/documentation/concepts)