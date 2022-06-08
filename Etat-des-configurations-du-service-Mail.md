# Organisation des configurations

## MariaDB Mailserver

* Une base de données à été implementer afin de stocker les utilisateur et les domaines.
* Elle tourne sur le VPS et pas dans un docker.

## Postfix

* Postfix est installer égalment sur le VPS et ne tourne pas sur un container docker.
* Les configurations sont faites.

## Dovecot

* Dovecot est installer égalment sur le VPS et ne tourne pas sur un container docker.
* Les configuration sont faites

# Etat de fonctionnement
 ### Voici les fonctionnalités qui fonctionnent :
  * Chaque employé possède son adresse mail
  * Les boîtes mail liées à ces adresses sont consultables depuis le serveur (fichier mailbox)
  * Les boîtes mail liées à ces adresses sont consultables par POP/IMAP depuis l’entreprise
  * Les boîtes mail liées à ces adresses sont consultables par POP/IMAP depuis n’importe où
  * Il est possible d'envoyer des mails entre personnes de l’entreprise
  * Il est possible d’envoyer des mails depuis n’importe quelle adresse vers une adresse de l’entreprise

 ### Ne fonctionnent pas :
  * Il est possible d'envoyer un mail depuis une adresse de l’entreprise vers l’extérieur





# Maintenance
## Procédure pour mettre à jour le(s) logiciel(s) serveur

<Liste des commandes avec explication de chaque étape>
## Procédure en cas d'ajout d'un nouvel utilisateur

<Liste des commandes avec explication de chaque étape>
## Procédure en cas de départ d'un employé

<Liste des commandes avec explication de chaque étape>
## Procédure en cas d'ajout d'une nouvelle page web

<Liste des commandes avec explication de chaque étape>
# Troubleshooting
## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

    Logs : Fichiers /X/Y/logs.log
    Procédure de test 1 : Taper la commande "...." pour tester la joignabilité du service. Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.
    Procédure de test 2 : Taper la commande "...." pour tester si le service répond XX à une requête YY. Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.

## Erreurs fréquentes

    * Dovecot ne sais pas lire de caractère special dans le mot de passe pour accèder à la DB, donc il faut ajouter des "XX#XS"
