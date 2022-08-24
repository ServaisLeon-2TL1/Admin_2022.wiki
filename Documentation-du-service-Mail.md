# Organisation des configurations

Les fichiers de configuration du service Mail ce trouvent ici [[https://github.com/ServaisLeon-2TL1/Admin_2022/tree/main/DNS]].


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

* Pour mettre à jour le service DNS bind9 ont doit effectuer cette commande:
> apt-get install --only-upgrade bind9

* Pour modifier un record on doit modifier le fichier zone "db.l2-3". Ensuite on doit reconstruire l'image avec cette commande:
> sudo docker build -t tag. 
* Et ensuite relancer l'image:
> sudo docker run -dit -p 53:53/udp tag



# Troubleshooting
## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

   * Logs : /var/log/syslog pour trouver les logs de bind9
   * Installation de dnsutils - apt install dnsutils
   * Effectuer des différents dig sur les différents services déployer:
     * > dig -t SOA l2-3.ephec-ti.be
     * > dig -t MX l2-3.ephec-ti.be
     * > dig -t smtp.l2-3.ephec-ti.be
     * > dig -t pop3.l2-3.ephec-ti.be
     * > dig -t imap.l2-3.ephec-ti.be
     * > dig -t www.l2-3.ephec-ti.be
   * Verifier le fichier de zone avec la commande suivante: named-checkconf /etc/bind/named.conf

## Erreurs fréquentes

   * Problème de syntaxe par exemple oublier de fermer un textes avec ";" ou terminer le nom de domaine par un ".".
   * Erreur dans l'adresse IP.
   * Le Glue Record n'est pas correctement encoder.

