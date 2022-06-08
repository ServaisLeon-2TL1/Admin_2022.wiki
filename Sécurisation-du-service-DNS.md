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

Pour créer und signature cryptographique des record DNS. Ils font simplement ajoutes cette ligne dans "named.conf.options":

![grafik](https://user-images.githubusercontent.com/56824199/172698126-c8eca506-be4e-48b2-8c47-3b5bc28a8ff2.png)

## Recursion

Pour éviter des attaques avec de nombreuses requêtes pour essayer de crasher le serveur on interdit les requêtes récurssives.
Pour cela on doit simplement ajouter ces deux lignes dans "named.conf.options":

![grafik](https://user-images.githubusercontent.com/56824199/172698764-dc1c82d3-44c3-4635-8b00-cf513938a392.png)







Sources:

*  https://www.ncsc.admin.ch/ncsc/de/home/infos-fuer/infos-unternehmen/aktuelle-themen/massnahmen-schutz-ddos.html
*  https://www.myrasecurity.com/de/was-ist-cache-poisoning/

