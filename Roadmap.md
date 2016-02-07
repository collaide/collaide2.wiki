# Utilisateurs
## Page de profil
## Page des groupes
## Edition du profil
## Notification
* Méthode de création des notifications √
* Afficher les notifications non lues dans le header √
* Page pour afficher les notifications de l'utilisateur √
* Notifications quand nouvelles activités dans un groupe
* Envoyer un mail toutes les X temps avec les notifications qui ont été créées
* icônes des notifications dans le header design
* Affichage des notifications dans une beau design

### Créer une notification quand:
* Groupe créé
* Invitation reçue
* nouvelle inscription
* Invitation acceptée -> au sender
* Nouvelles activités dans un groupe (selon les choix de l'utilisateur)

# Groupes
## Création √
* Etape 1 donner le nom du groupe √
* Etape 2 Authentifier l'utilisateur
  - Utilisateur nom membre de collaide √
  - Utilisateur membre de collaide √
  - Réseaux sociaux √
  - Disposition claire des trois cas sur une page √
* Etape 3(suivant les cas) Authentifier / Inscrire l'utilisateur √
* Etape 4 Page de fin √

## Invitation √
* Inviter par e-mail √
* Inviter un membre de collaide √
* Annuler une invitation √
* Page d'invitation depuis le profil √

## Accueil
* Activités du groupe + présentation des services

## Activités
> Activités pour:

* Création d'un sujet
* Commenter un sujet
* Suppression d'un sujet
* invitation créée
* nouvel utilisateur
* utilisateur supprimé
* invitation supprimée
* paramétrer la façon d'être informée des activités d'un groupe: √
  * chaque heure √
  * jamais √
  * chaque jours √

## Permissions
* Système de permission général, proche de cancan √
* Permissions dans un fichier avec passage de variables depuis le contrôleur √
* utiliser les permissions dans les vues avec une méthode du type `can?`
* permissions pour chaque page

## Discussions √
### Index des discussions √
* Lister les discussions dans un tableau √
* infinite scroll √
* formulaire pour un nouveau sujet √
* formulaire caché et drop-down quand clique sur un bouton (sticky) √

### Show des discussion √
* Bonne présentation du sujet √
* Sanitize du contenu √
* Formulaire de réponse √
* Formulaire de réponse en drop-down √
* Affichage des commentaire √
* Pagination et rechargement des commentaires à la demande -> prochaine version
* Indicateur sticky du numéro du commentaire visualisé √
* auto-scroll vers un commentaire précis √
* Sauvegarde du dernier commentaire vu √
* édition d'un message √
* édition dans la page (Ajax) d'un message √
* suppression d'un commentaire √
* suppression d'un sujet √
* Correction du sanatize (quand on souligne, ça plante) √ -> cf issue #2
* Ajouter une marge de 15 px par dessus le bouton répondre √
* Renommer le bouton "Répondre" en "Annuler" lorsque le tiny mce est ouvert (pour écrire une réponse) √
* Effacer le contenu quand on clique sur annuler lorsqu'on veut éditer un message √
* Enlever la marge du menu de navigation de gauche, qu'il soit presque coller au menu du groupe √
* Ajouter les informations de la réponse (date de la réponse, et voir si autre) √
* Ok pour grisé un message sur deux, mais il faut prendre toute la div (pour que ça soit gris, du trait de début, au trait de fin) √
* Lorsqu'un message est supprimé, mettre une petit message comme quoi un message a été supprimer (sauf si personne ne l'a encore lu). √
* Lorsqu'un message est édité, mettre une petite note "Ce message a été édité la dernière fois le ... à xh" √

## Dépot de fichiers

* Refractor the JS code
* translations
* afficher un  spinbar avant le chargement √
* afficher un message d'erreur si besoin
* implémentation des permissions
* commenter un élément
* garder une trace de chaque changement (papertrail ?)

### Upload

* sélection de fichiers multiples √
* upload par drag-n-drop √
* barre de progression √
* barre de progression pour multiple upload
* arrêt de l'upload √
* affichage des erreurs
* upload par drag'n'drop dans un dossier

### Structure

* Représentation d'où l'on est dans le système de fichier (fil d'arianne) √
* afficher quand il n'y a pas d'éléments √
* pouvoir trier les éléments par différents attributs (nom, date de modification, ...)
* représenter les éléments d'un dossier dans un tableau √
* Se déplacer dans les dossiers √
* infinite scroll

### Opérations

* Séléctionner plusieurs éléments pour appliquer la même opération
* supprimer un élément √
* afficher un message d'erreur pour la suppression d'un élément
* afficher un spinbar pendant la suppression
* ajouter un élément dans le presse-papier
* déplacer un élément par drag'n'drop
* télécharger un fichier √
* télécharger un dossier √
* dézipper un fichier zip
* copier un élément depuis le presse-papier
* déplacer un élément depuis le presse-papier
* renomer un élément

### Visualisation

* afficher le fichier de différentes manières suivant son type
    * afficher dans `<pre><code>` les fichiers de types texte √
    * ajouter la coloration syntaxique
    * afficher un lecteur de vidéo
    * afficher les images avec un modal pour la taille rélle
    * afficher les pdf dans le navigateur
* spinbar en attendant l'affichage du fichier √
* Message quand le fichier ne peut pas être affiché √
* afficher de manière claire les infos sur le fichier
* éditer un fichier text
    
## Administration
- Décider quand on reçoit des notifications pour les activités du groupe (à chaque activité, tous les jours, jamais) √

### Gestion des membres

* afficher les membres du groupe √
* attribuer un rôle à un membre
* supprimer un membre du groupe

### Visibilité du contenu

* paramétrer quel rôle peut voir quel contenu

# Feature tests

## Groupes

### Discussions

Un groupe est créé avec le créateur est un membre normal (user1). Le créateur et user1 effectuent les opérations suivantes:

* Créer une nouvelle discussion
* Répondre à une discussion
* Editer sa discussion
* Editer sa réponse
* Supprimmer sa discussion
* Supprimer sa réponse
* Lire toutes les discussions

Un administrateur peut:

* Lire/Editer/supprimer n'importe quel message ou discussion

### Fichiers

Un groupe est créé avec le créateur est un membre normal (user1). Le créateur et user1 effectuent les opérations suivantes:

* Voir les éléments du root folder [x]
* Cliquer sur un dossier et voir ses éléments [x]
* Ajouter un fichier
* Créer un dossier
* Supprimer son propre élément
* visualiser un fichier
* télécharger un dossier
* télécharger un fichier
