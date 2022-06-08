# Analyse du service WEB

Responsable : Léon Servais



## Besoins techniques 

La société woodytoys à besoin d'un plan d'adressage pour tout ces bureaux/départements avec les besoins suivant:

1. Elle doit être accessible depuis Internet en VoIP, pour que les client peuvent contacter la société.
2. Avec l'adresse contact@woodytoys.be.
3. Les appels doivent arriver chez la sécrétaire.
4. Les employés doivent pouvoir communiquer entre eux dans l'entreprise (en interne) mais aussi depuis l'extérieur avec un GSM pour les commerciaux qui sont souvent en route.
5. Les ouvriers ont un téléphone dans l'atelier et dans le hangar pour communiquer avec les autres département en interne.
6. La secrétaire possède un soft phone sur son ordinateur pouvant joindre tout le monde.
7. Le service comptable à deux bureaux, il a donc besoin d'un numéro pour chaque bureaux. En plus de ca il a besoin d'un numéro unique qui est là pour contacter le premier comptable disponible.
8. Les commerciaux peuvent joindre tout le monde à l'intérieur et à l'extérieur sauf le directeur. S'ils sont en déplacement ils ont un GSM.
9. La direction dispose d'un numéro qui peut joindre tous les postes internes comme externes. Pour joindre le directeur l'appel doit d'abord passé par la secrétaire.
10. Les employés ont une boîte vocal.
11. Bientôt l'entreprise va ce fusionner avec une autre entreprise quel va acheter, donc le plan d'adressage doit être prévu pour que les deux entreprises savent communiquer entre eux.


* Mise en place de deux serveur web, un pour le site web statique www.woodytoys.be et un pour le site web dynamique connecter à une DB b2b.woodytoys.b
* Configuration du DNS pour résolver l'adresse du site web
* Un logiciel pour configurer la base de données
* Que le tout soit connecter à internet
* Sécuriser les sites web + la DB

## Identification et comparaison des solutions possibles

Il existe deux solutions très connus possibles. Apache et NGINX, les deux sont gratuits. Ici en dessous vous trouvez une liste comparatif:
1&2
| Caractéristique | NGINX | Apache |
|---|---|---|
| Prix | Gratuit | Gratuit |
| Language | C | C |
| Apparistion | 2002 | 1995 |
| Système opérateur | FreeBSD, Linux, Solaris, IBM AIX, HP-UX, macOS, Windows | Windows, macOS, Linux |
| Documentation | Complèt | Complèt |
| Utilisation | Serveur web et reverse proxy | Serveur Web |
| Traffique | Sait gérer beaucoup de requests | Perfomance réduite quand il y a beaucoup des requests en même temps |
| Sécuration | SSL/TLS | SSL/TLS |



## Choix et justification d'une solution

Asterisk convient parfaitement à la mise en place de systèmes dits PBX. Le terme PBX (Private Branch
Exchange) est souvent utilisé comme synonyme du système téléphonique local. L'avantage de ce
système est que les appels internes peuvent être effectués directement et que le propriétaire du
système téléphonique peut effectuer des appels internes gratuitement. Toutes les lignes externes
restent inchangées, sans frais.

## Schéma du réseau WoodyToys

Chaque département à son prope VLAN qui facilite l'agencement de adresse IP.
Les deux sites étant en DMZ (www et b2b), ils sont  accessibles via Internet dont un sur le réseau interne de l'entreprise.
![grafik](https://user-images.githubusercontent.com/56824199/168845125-d8e23f12-76e2-4f56-b964-b72cb1543e5f.png)
 


## Liste des tâches

    * Étape 1 : Configurer IIS. ...
    * Étape 2 : Télécharger les fichiers. ...
    * Étape 3 : Extraire les fichiers. ...
    * Étape 4 : Configuration d'Apache. ...
    * Étape 4 : modification de la racine de la page Web (facultatif) ...
    * Étape 5 : Test de votre installation. ...
    * Étape 6 : installation d'Apache en tant que service Windows.



## Sources

 * [1] Tonino Jankov, "Nginx gegen Apache: Webserver Showdown", 10 février 2022, https://kinsta.com/de/blog/nginx-vs-apache/ [10.05.2022]
 * [2] KnowHow, "NGINX vs. Apache: Die beliebtesten Open-Source-Webserver im Vergleich", 8 novembre 2017, https://www.ionos.de/digitalguide/server/knowhow/nginx-vs-apache-ein-webserver-vergleich/ [10.05.2022]
 * [3] https://de.ryte.com/wiki/Apache_HTTP_Server