# Organisation des configurations

Les fichiers de configuration du service Mail ce trouvent ici [[https://github.com/ServaisLeon-2TL1/Admin_2022/tree/main/Mail]].


Organisés de la manière suivante :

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
    - virtual email2email.cf
    - virtual-users.cf

* opendkim
 
    - KeyTable
    - SigningTable
    - TrustedHosts

* spamassassin

    - local.cf
    - spamassassin








# Maintenance

## Procédure pour mettre à jour le(s) logiciel(s) serveur

* Pour mettre à jour le service Postfix ont doit effectuer cette commande:
   - `apt-get install --only-upgrade postfix`
   - `systemctl restart postfix`

* Pour mettre à jour le service Dostfix ont doit effectuer cette commande:
   - `apt-get install --only-upgrade dovecot`
   - `systemctl restart dovecot`

* Pour mettre à jour le service spamassassin ont doit effectuer cette commande:
   - `apt-get install --only-upgrade spamassassin`
   - `systemctl restart spamassassin`



* Pour modifier un record on doit modifier le fichier zone "db.l2-3". Ensuite on doit reconstruire l'image avec cette commande:
> sudo docker build -t tag. 
* Et ensuite relancer l'image:
> sudo docker run -dit -p 53:53/udp tag



# Troubleshooting
## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

   * Logs : `cat /var/log/syslog` pour trouver les logs de Postfix et Dovecot
   * 

## Erreurs fréquentes

   * Sans intention de fermer ces variables avec ">" dans le fichier dovecot/10-ssl.conf
      - `ssl_cert = </etc/letsencrypt/live/mail.l2-3.ephec.de/fullchain.pem`
      - `ssl_key = </etc/letsencrypt/live/mail.l2-3.ephec.de/privkey.pem`

   * Checker si tout les ports nécessaire sont ouvert:
      - `sudo ufw status` -> besoin de 143(IMAP), 465(SMTPS), 587(SMTP), 993(IMAPS), 995(POP3S)

   * Prévoir un VPS assez grand ou envoyer un mail d'alerte si la mailbox est bientôt remplie.

   

