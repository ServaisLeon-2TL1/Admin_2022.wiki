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

## Comment ajouter des records?

# Records DNS

> Dans le fichier l2-3.ephec.de

>> Pour ajouter un serveur mail avec le domaine "ephec-ti.be" ajouter ces records:

* @               IN     MX       10     mail.ephec-ti.be.
* mail            IN     A               51.68.172.249
* smtp            IN     CNAME           mail
* pop3            IN     CNAME           mail
* imap            IN     CNAME           mail

> > Pour ajouter un serveur WEB "XXX.l2-3.ephec.de"

* XXX     IN      A       51.68.172.249

 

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

## Erreurs fréquentes (symptômes - explication - correction)

*  Il faut être très attentif aux configurations DNS pour maintenir le bonne synthaxe. Il ne faut jamais oublier un "." ou un " ;", sinon le serveur ne peut pas interpréter les records.
* Après avoir signé la zone avec dnssec, n'oubliez pas d'ajouter le nouveau fichier de zone signé dans "named.conf.local".
* Ne pas oublier de mettre le nom de la zone correcte quand vous copier une config en haut du fichier de zone ($ORIGIN).
* Libérer le port 53 sur UDP et TCP lors de l'exécution du conteneur Docker.
* Si le serveur est lent pour télécharger des packages ajouter ces nameservers dans "resolv.conf"
> nameserver 8.8.8.8
nameserver 8.8.4.4
nameserver 2001:4860:4860::8888
nameserver 2001:4860:4860::8844


