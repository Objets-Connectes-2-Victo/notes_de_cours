---
title: "Mon premier objet connecté"
---

# Mon premier objet connecté

1. Reproduisez le [programme qui permet au Arduino Nano 33 IoT de se brancher au Wi-Fi](https://infocegepvicto.apical.xyz/courses/objets-connectes-2/fiche/mon_premier_programme_pour_arduino_nano/) . Téléversez le programme sur votre Arduino Nano puis testez-le.
2. Ajustez le code de ce programme afin qu'il affiche dans le moniteur série un texte (un mot ou deux) qui indique la qualité du signal. Utilisez les valeurs fournies dans cet article : [https://www.metageek.com/training/resources/understanding-rssi](https://www.metageek.com/training/resources/understanding-rssi/) . Le texte affiché doit être en français.
3. Vous devez poursuivre la configuration de votre serveur HTTP.
  1. Configurez Caddy pour qu'il [gère correctement les erreurs HTTP](../autres-configurations-caddy/gerer-les-codes-derreur-http-avec-caddy.md) .
    1. Écrivez un fichier `404.html` qui réagira correctement aux erreurs 404.
    2. Écrivez un fichier `500.html` qui réagira correctement aux erreurs 500.
    3. Assurez-vous que ces fichiers respectent les caractéristiques d'une bonne page d'erreur 404 ou 500.
    4. Tout autre code d'erreur affichera simplement « Erreur non gérée ».
  2. [Configurez Caddy pour qu'il puisse interpréter le PHP](../autres-configurations-caddy/installer-php-sur-un-serveur-caddy.md) .
    1. N'oubliez pas d'activer la journalisation des erreurs PHP.
    2. Écrivez un fichier `phpinfo.php` qui permettra d'afficher les configurations PHP actives sur le serveur.
  3. [Installez MySQL](../autres-configurations-caddy/installer-mysql-sur-un-serveur-caddy.md) sur le Pi puis créez un fichier PHP qui affichera les données d'une table de test.
  4. [Configurez Caddy pour que seulement deux de vos collègues y aient accès](../autres-configurations-caddy/restreindre-lacces-a-certaines-adresses-ip.md) . Une fois les tests complétés, laissez les configurations en place mais mettez-les en commentaire.
  5. Comme vous devriez le faire après chaque modification à votre serveur, [copiez sur votre ordinateur](https://infocegepvicto.apical.xyz/courses/objets-connectes-2/fiche/copier_un_fichier_sur_une_machine_linux_a_partir_d_un_autre_ordinateur/) le fichier `Caddyfile` ainsi que le contenu du dossier `/var/www` . Si vous avez pris le temps de créer un fichier bash pour cette tâche, c'est le temps de l'utiliser. Sinon, il est toujours temps de le créer!
4. Modifiez votre programme qui contrôle un servomoteur à partir de la valeur d'un potentiomètre. Votre programme doit prendre la valeur qui a été envoyée au servomoteur et, à chaque 30 secondes, de transférer la dernière valeur lue à un programme PHP. Ce programme se chargera de récupérer cette valeur puis de l' [inscrire dans un fichier journal](../travailler-avec-un-fichier-journal-php/ecrire-dans-un-fichier-journal-en-php.md) .
5. Assurez-vous que votre objet connecté demeure réactif en tout temps. Autrement dit, vous ne pouvez pas faire une pause de 30 secondes dans le programme pour assurer qu'il n'y a pas trop de requêtes HTTP. Il faut permettre au moteur de réagir au potentiomètre en tout temps mais faire l'envoi seulement aux 30 secondes. Effectuez ces tests pour vous assurer que votre code est bon :
  1. Au départ du programme, le servo bouge et la donnée est envoyée au serveur.
  2. Dès que vous tournez le potentiomètre, le servo bouge. Notez que puisque Arduino Nano 33 IoT n'a qu'un seul coeur et donc qu'il ne peut pas faire de multitâche. Il est normal que pendant la requête HTTP, il y ait un petit moment pendant lequel le servo ne répond pas.
  3. Une donnée est envoyée au serveur à toutes les 30 secondes, que le potentiomètre ait bougé ou non.
6. Maintenant que vous avez correctement effectué la récupération d'une valeur en provenance du Arduino, modifiez votre code PHP pour que la valeur soit [enregistrée dans une base de données,programmation](../autres-configurations-caddy/installer-mysql-sur-un-serveur-caddy.md) . Il faudra enregistrer un court texte qui décrit le contexte (ex : servomoteur contrôlé par potentiomètre), la valeur reçue, la date et l'heure de même que l'adresse IP d'où la requête provient.

FIN PARTIE 1

1. Calculez le nombre d'enregistrements qui seront ajoutés en une journée, en un mois, en un an. Est-ce que le type choisi pour votre id permet d'enregistrer tout ça? Et si votre programme roulait pendant 5 ans avec un enregistrement aux 10 secondes? Et si, en plus, les données provenaient de 20 capteurs différents? Et pensez à ajouter X10 pour plus de sécurité.
2. Modifiez votre programme Arduino pour que la valeur soit transférée au serveur HTTP seulement lorsqu'elle est modifiée par rapport à la valeur lue précédemment. Ou plutôt, puisque le potentiomètre n'est pas très précis, la valeur sera transférée si elle a plus de 10 unités de différence. De plus, il ne doit pas y avoir plus d'une valeur envoyée à chaque tranche de 10 secondes. Effectuez ces tests pour vous assurer que votre code est bon :
  1. Au départ du programme, le servo bouge et la donnée est envoyée au serveur.
  2. Si vous tournez le potentiomètre après avoir attendu 10 secondes, le servo bouge et la donnée est envoyée au serveur.
  3. Si vous tournez le potentiomètre sans attendre 10 secondes, le servo bouge mais la donnée n'est pas envoyée au serveur.
  4. Si vous ne touchez plus à rien, dès que le 10 secondes sera écoulé, la donnée sera envoyée au serveur.
3. Afin d'éviter que la base de données devienne inutilement trop grosse, mettez en place un système d'historisation des données. À vous de déterminer le fonctionnement de l'historisation. Suggestion : lancez l'historisation à l'aide de l' [utililtaire cron](https://infocegepvicto.apical.xyz/courses/objets-connectes-2/fiche/lancer_une_tache_de_facon_automatique_crontab/) .
4. Maintenant que les données de votre capteur sont enregistrées dans la base de données et qu'un système d'historisation est en place, créez une page Web qui affichera les données récentes et une autre page Web qui affichera les données historisées. Ces pages pourront être affichées à partir de votre page d'accueil. Assurez-vous que votre programme soit [fonctionnel, sécuritaire, robuste, convivial, performant et clair](https://infocegepvicto.apical.xyz/courses/objets-connectes-2/fiche/les_qualites_d_un_bon_programme_php/) . Avez-vous pensé au ORDER BY ???!!!
5. OPTIONNEL : ajustez votre fichier bash de sauvegarde pour qu'il génère également un script SQL de votre base de données.
6. OPTIONNEL : affichez l'adresse IP du Arduino Nano dans le moniteur série.
7. OPTIONNEL : raffinez votre système d'historisation.
  1. Si une erreur survient à quelque part dans le processus, vous devez journaliser cette erreur dans un fichier permanent (donc pas à l'aide de la fonction `log_debug()` ) avec un niveau de type `erreur` et non `debug` .
  2. Les informations journalisées devront comprendre l'erreur SQL s'il y a lieu de même que la liste des informations qui n'ont pas pu être enregistrées.
8. OPTIONNEL : afin de pouvoir connaître l'adresse IP du Arduino même lorsqu'il n'est pas branché à l'ordinateur, faites en sorte que la DEL interne du Nano clignote un nombre de fois qui correspond au dernier chiffre de son adresse IP.
9. OPTIONNEL : Ceci est un défi. Vous devez mettre en place un multitâche simulé. Écrivez un algorithme qui fera en sorte qu'aucune tâche ne peut durer plus de X millisecondes sans risquer d'être interrompue. Votre programme donnera le contrôle à chaque tâche à tour de rôle (ex : envoyer requête HTTP, envoyer commande au servo). Dans le cas où il doit envoyer une commande au servo mais que la requête HTTP n'est pas terminée, il doit la mettre en attente et l'exécuter à nouveau lorsqu'il n'aura plus d'autres tâches à exécuter.
10. Remettez un zip de votre projet sur Teams. Ce zip doit comprendre :
  1. Votre code Arduino
  2. Votre fichier Caddyfile
  3. Tous les fichiers de votre site Web
  4. Un script SQL de votre base de données
