Pour utiliser les notifications:

Regarder le fichier d'exemple `app/notifications/user_notifications.rb`

Pour savoir comment créer une notification regarder les spec et la méthode invitations de GroupCreatorController

Le principe est le suivant:

### On enregistre la notification dans la bd avec comme  paramètres:
  * la classe à instancier
  * la méthode d'instance à appeler
  * les valeurs à passer dans la méthode d'instance. Les valeurs peuvent être n'import quel objet. ** A savoir ** que les objets de type ActiveRecord (models) sont automatiquement encodés en string avec la gem GlobalID. Les autres objets ne sont pas sauvegardés tels quels dans la bd, mais uniquement la valeur de leur méthode to_s

### Quand il y a besoin d'afficher une notification.
  * la méthode `print_notification` de la class Notification est appelée. Cette méthode va instancier les objets ActiveRecord avec la gem GlobalID
  * Instancier la classe dont le nom correspond au champ klass_name (de Notification)
  * appeler la méthode dont le nom est stocké dans le champ method_name
  * passer les arguments, y compris les objets AR instanciés à la méthode. Les arguments sont stocké dans un champ de la classe Notification