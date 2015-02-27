# Utilisateurs
## Page de profil
## Page des groupes
## Edition du profil
## Notification
* Méthode de création des notifications √
* Afficher les notifications non lues dans le header √
* Page pour afficher les notifications de l'utilisateur √
* Notifications quand nouvelles activités dans un groupe
* Paramétrer quels notifications l'utilisateur veut recevoir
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
## Création
* Etape 1 donner le nom du groupe √
* Etape 2 Authentifier l'utilisateur
  - Utilisateur nom membre de collaide √
  - Utilisateur membre de collaide ~
  - Réseaux sociaux √
  - Disposition claire des trois cas sur une page
* Etape 3(suivant les cas) Authentifier / Inscrire l'utilisateur √
* Etape 4 Page de fin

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
* paramétrer la façon d'être informée des activités d'un groupe:
  * pour chaque activité
  * jamais
  * pour des activités spécifiques
  * recevoir les activités par e-mail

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
## Administration
- Décider quand on reçoit des notifications pour les activités du groupe (à chaque activité, tous les jours, jamais)

### Gestion des membres
### Visibilité du contenu