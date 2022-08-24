# Organisation des configurations

Les fichiers de configuration du service Mail ce trouvent ici [[https://github.com/ServaisLeon-2TL1/Admin_2022/tree/main/Mail]].


### Organisés de la structure suivante :

* db

    - db-create.sql
    - user-add.sql

* dovecot

    - 10-auth.conf
    - 10-mail.conf
    - 10-ssl.conf
    - auth-sql-conf.ext
    - dovecot-sql.conf.ext
    - dovecot.conf

* postfix

    - main.cf
    - master.cf
    - virtual-aliases.cf
    - virtual-domains.cf
    - virtual-users.cf

* opendkim
 
    - KeyTable
    - SigningTable
    - TrustedHosts

* spamassassin

    - local.cf
    - spamassassin

### Explication des différents fichier

* **postfix**

    - main.cf
     > `Le fichier main.cf est le noyau de votre configuration Postfix. Presque tous les changements de configuration se produisent dans ce fichier. Ne liste qu'une partie des quelque 300 paramètres pendant l'installation de Postfix. La plupart des paramètres Postfix n'ont pas besoin d'être modifiés, mais la flexibilité est là quand elle est nécessaire. `

    - master.cf
     > `Le fichier master.cf contient une ligne pour chaque service ou transport Postfix. Chaque ligne comporte des colonnes qui spécifient comment chaque programme doit fonctionner dans le cadre du système Postfix global.`

    - virtual-aliases.cf & virtual-domains.cf & virtual-users.cf
     > `Permettent de récupérer les adresses mail des aliases, des domaines ainsi que les utilisateurs.`
    

* **dovecot**

    - 10-auth.conf
     > `Si vous voulez utiliser TLS/SSL ou non et indiquez les informations d'authentification avec un include.`

    - 10-mail.conf
     > `Ici, on peut indiquer où l'on souhaite placer les boîtes aux lettres des utilisateurs.`

    - 10-ssl.conf
     > `Si l'on utilise TLS/SSL et les dossiers où se trouvent les certificats`

    - auth-sql-conf.ext
     > `Montre à Dovecot les informations sur la façon d'accéder aux boîtes aux lettres dans la base de données`

    - dovecot-sql.conf.ext
     > `Il contient toutes les informations nécessaires pour que Dovecot puisse se connecter à la base de données et rechercher les utilisateurs, etc...`

    - dovecot.conf
     > `La configuration par défaut démarre à partir de dovecot.conf, qui contient une instruction !include conf.d/*.conf pour lire le reste de la configuration. `
    


* **spamassassin**

    - local.cf
     > `A partir de quand un mail est considéré comme "Spam" à l'aide d'un score` 
   
    - spamassassin
     > `Si l'on veut activer ou déactiver le filtre spam`



# Maintenance

## Procédure pour mettre à jour le(s) logiciel(s) serveur

### Ne pas oublier:

Avant chaque mise à jour: **`systemctl stop "service"`**
Après chaque mise à jour: **`systemctl start "service"`**

* Pour mettre à jour le service Postfix ont doit effectuer cette commande:
   - **`apt-get install --only-upgrade postfix`**

* Pour mettre à jour le service Dovecot ont doit effectuer cette commande:
   - **`apt-get install --only-upgrade dovecot`**

* Pour mettre à jour le service spamassassin ont doit effectuer cette commande:
   - **`apt-get install --only-upgrade spamassassin`**


##  Ajouter/Supprimer/Modifier/Lire des boites mail

### Connecter à la DB (La même étappe pour ajouter/supprimer/modifier)

   - **`sudo mysql -uroot -p`**
   - Password: **`MariaDB`**

### Ajouter

* Exemple pour ajouter l'utilisateur "Contact" avec l'adresse mail "contact@l2-3.ephec.de"

  > **INSERT INTO virtual_Users (domain_name,email,password,fullname,department)**
  **VALUES ('l2-3.ephec.de','contact@l2-3.ephec.de',TO_BASE64(UNHEX(SHA2('contact', 512))),'Contact','EPHEC');**

### Supprimer

* Exemple pour supprimer l'utilisateur avec l'adresse mail "contact@l2-3.ephec.de"

  >  **Delete FROM `virtual_Users` WHERE email='contact@l2-3.ephec.de';**
  
### Modifier

* Exemple pour modifier l'utilisateur "Contact" avec l'adresse mail "contact@l2-3.ephec.de" avec la nouvelle adresse mail "vente@l2-3.ephec.de".

   > **UPDATE `virtual_Users` SET email='vente@l2-3.ephec.de' WHERE email='contact@l2-3.ephec.de';**

### Lire boite mail

* Exemple pour lire la boite mail de l'utilisateur avec l'adresse mail "contact@l2-3.ephec.de"

   > **sudo mail -f /var/mail/l2-3.ephec.de/contact/**

# Troubleshooting
## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

   * Logs : `cat /var/log/syslog` pour trouver les logs de Postfix et Dovecot
   * Logs : `cat /var/log/spamassassin/spamd.log` pour trouver les logs de spamassassin
## Erreurs fréquentes

   * Sans intention de fermer ces variables avec ">" dans le fichier "dovecot/10-ssl.conf" peux faire planter tout
      - `ssl_cert = </etc/letsencrypt/live/mail.l2-3.ephec.de/fullchain.pem`
      - `ssl_key = </etc/letsencrypt/live/mail.l2-3.ephec.de/privkey.pem`

   * Checker si tout les ports nécessaire sont ouvert:
      - `sudo ufw status` -> besoin de 143(IMAP), 465(SMTPS), 587(SMTP), 993(IMAPS), 995(POP3S)

   * Prévoir un VPS assez grand ou envoyer un mail d'alerte si la mailbox est bientôt remplie.

   

