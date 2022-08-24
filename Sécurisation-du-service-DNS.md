# Identification des risques

## DOS/DDOS attaque

> Le DDoS (Distributed Denial of Service) est une attaque contre un système informatique visant à détruire sa disponibilité. Cela peut avoir des conséquences économiques importantes pour les victimes. Contrairement aux attaques DoS simples, les attaques DDoS proviennent de nombreux ordinateurs répartis.

> > * Contre-mesures:
Duplication du serveur DNS pour qu'il y a toujours un de disponible, en plus de ca on peut configurer un pare-feu qui ne laisse que passer certains protocols autorisé.

##  Cache Poising

> L'un des principaux types d'attaques est l'empoisonnement du cache. L'attaquant envoie l'adresse DNS manipulée au résolveur DNS, qui la stocke ensuite dans le cache DNS. En principe, un résolveur DNS est un serveur de noms qui traduit les noms en adresses IP sur la base des requêtes des utilisateurs. Ainsi, lorsqu'un utilisateur recherche une adresse sur un ordinateur, le résolveur DNS redirige l'ordinateur vers le serveur manipulé. L'utilisateur accepte automatiquement le contenu d'un serveur qui n'est en fait pas autorisé et ne se rend pas compte qu'il télécharge un contenu infecté.

> > * Contre-mesures:
Par exemple, les requêtes DNS peuvent être protégées par des cookies DNS. Cela garantit la fiabilité et l'intégrité du client, du serveur et des données envoyées entre eux. L'implémentation de la technologie DNSSEC promet également une protection contre l'empoisonnement du cache.


##  Man-in-the-Middle (MITM)

> Lors de l'utilisation d'une attaque par usurpation de DNS, l'attaquant tente d'introduire des données de cache DNS corrompues dans un hôte afin d'utiliser son nom de domaine pour accéder à un autre hôte. Il en résulte que la victime, croyant transmettre des données à une source fiable, envoie des informations sensibles à un hôte malveillant.

> > * Contre-mesures:
Que faire confiances à des sites HTTPS. Protéger le serveur DNS avec un pare-feu.


# Contre-mesures mise en place.

## DNSSEC

Pour créer und signature cryptographique des record DNS on doit suivre ces étappes:

1. `dnssec-keygen -a RSASHA256 -b 2048 -f KSK l2-3.ephec.de`    -> Création de Key Signing Key
2. `dnssec-keygen -a RSASHA256 -b 1280 l2-3.ephec.de`    -> Création de clés pour le fichier de zone
3. Dans "named.conf.options" ajouter:
![grafik](https://user-images.githubusercontent.com/56824199/186532666-d75cbdda-5395-46d3-9807-4a5d08fa9e04.png)
4. Ajouter les deux fichier dans "db.l2-3"
![grafik](https://user-images.githubusercontent.com/56824199/186532741-a4f922b1-6794-4435-8201-46170ad50a4a.png)
5. `sudo dnssec-signzone -o l2-3.ephec.de -N INCREMENT -t -k Kl2-3.ephec.de.+008+22306.key db.l2-3 Kl2-3.ephec.de.+008+40161.key`    -> Pour signer la zone
6. Pas oublier d'ajouter le fichier "db.l2-3.signed" génerer avec la commande si dessus dans "named.conf.local"



> Test

![grafik](https://user-images.githubusercontent.com/56824199/186531532-f80c5676-712a-4070-b12f-ce0d58a65ecc.png)


## Recursion

Pour éviter des attaques avec de nombreuses requêtes pour essayer de crasher le serveur on interdit les requêtes récurssives.
Pour cela on doit simplement ajouter ces deux lignes dans "named.conf.options":

![grafik](https://user-images.githubusercontent.com/56824199/172698764-dc1c82d3-44c3-4635-8b00-cf513938a392.png)



## Transfert de zone

* Pour empêcher le transfert de zone il suffit d'ajouter dans "named.conf.options":
`allow-transfer { none; };`

Sources:

*  https://www.ncsc.admin.ch/ncsc/de/home/infos-fuer/infos-unternehmen/aktuelle-themen/massnahmen-schutz-ddos.html
*  https://www.myrasecurity.com/de/was-ist-cache-poisoning/
*  https://blog.apnic.net/2019/05/23/how-to-deploying-dnssec-with-bind-and-ubuntu-server/

