# Organisation des configurations

Les fichiers de configuration du service DNS se trouvent ici [[https://github.com/ServaisLeon-2TL1/Admin_2022/tree/main/DNS]].

Organisés de la manière suivante :

Dans le container créer par le dockerfile les fichier de configuration sont placer dans /etc/bind

    |_etc
         /bind
               -db.l2-3
               -named.conf.local
               -named.conf.options

* Le fichier db.l2-3 contient tout les records pour résoudre toutes les requêtes DNS de chaque service sur le domaine l2-3.ephec-ti.be
* Le fichier named.conf.local contient la configuration par zone. En ce moment il y a qu'une zone mais il peut y avoir plusieurs si on le souhaite.
* Le fichier named.conf.options est la pour configurer les paramètres de sécurité ou autres configuration pour toutes les zones du serveur.

Car il y a qu'un DNS externe l'organisation des fichier est très basique est simple à comprendre.


# Maintenance
## Procédure pour mettre à jour le(s) logiciel(s) serveur

* Pour mettre à jour le service DNS bind9 ont doit effectuer cette commande:
> apt-get install --only-upgrade bind9

* Pour modifier un record on doit modifier le fichier zone "db.l2-3". Ensuite on doit reconstruire l'image avec cette commande:
> sudo docker build -t tag. 
* Et ensuite relancer l'image:
> sudo docker run -dit -p 53:53/udp tag


<Liste des commandes avec explication de chaque étape>
## Procédure en cas d'ajout d'une nouvelle page web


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

