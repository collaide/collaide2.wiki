# Roadmap pour la version 1.0 Beta

## Topbar

* rendre plus visible l'élément créer un groupe dans le menu groupe

## Page d'accueil
### Connecté

* Fil d'actualité
* Incitation à créer un groupe du genre: 1. créer un groupe avec un gros bouton 2. inviter des amis 3. discuter et partager de fichiers

### Non connecté
* Création d'un groupe plus visible
* Description, si possible avec des images (genres logo dessinés) de ce que fait collaide

### Création d'un groupe
* [BUG] Inviter un utilisateur existant

    ``
    Completed 500 Internal Server Error in 551ms
    NoMethodError (undefined method `id' for nil:NilClass):
    app/models/activity/activity.rb:177:in `block in create_notification'
    app/models/activity/activity.rb:176:in `create_notification'
    app/controllers/concerns/activity_concern.rb:50:in `create_activity'
    app/controllers/concerns/activity_concern.rb:8:in `create_group_activity'
    app/controllers/group/invitations_controller.rb:20:in `create'
    ``

* [BUG] Inviter un utilisateur inconnu par adresse mail

    ``
    NoMethodError (undefined method `id' for nil:NilClass):
    app/models/activity/activity.rb:177:in `block in create_notification'
    app/models/activity/activity.rb:176:in `create_notification'
    app/controllers/concerns/activity_concern.rb:50:in `create_activity'
    app/controllers/concerns/activity_concern.rb:8:in `create_group_activity'
    app/controllers/group/invitations_controller.rb:20:in `create'
    ``
    
*

## Géneral sur le serveur de prod

* Vérifire l'installation de image magick
* tester la connexion par facebook
* Tester la connexion par google


## Connexion

* Répetition du message "email ou mot de passe incorrect"

## Groupes

### Accueil

* Fil d'actualité

### Discussion

* Un membre ne devrait pas pouvoir modifier le message d'un autre membre

### Notifications

* nouvelle discussion
* Nouveau message dans une discussion

## Utilisateurs

* Affichae différent suivant son propre compte ou compte d'un autre utilisateur

