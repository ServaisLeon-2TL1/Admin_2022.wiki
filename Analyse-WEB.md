# Analyse du service WEB

Responsable : Léon Servais

Statut de l'étape : en cours de réalisation

## Besoins techniques 

Woodytoys souhaite avoir un site web vitrine avec l'adress suivante: www.woodytoys.be, tout le monde peut le voir. Et un deuxième site avec l'adresse suivante b2b.woodytoys.be pour ces clients car celle si sera connecter à une base de données.

* Configuration du DNS pour résolver l'adresse du site web
* Un logiciel pour configurer la base de données
* Que le tout soit connecter à internet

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
| Traffique | Sait gérer beaucoup de requests | N'est pas capable de gérer plusieur requests qvec beaucoup de contenu |
| Sécuration | SSL/TLS | SSL/TLS |



## Choix et justification d'une solution

Mon choix sera Apache car il est:
* stable
* beaucoup de tuto
* gratuit est deploiment rapide
* bonne documentation
Parmi les candidats identifiés plus haut, présenter celui qui a été choisi.  Indiquez quels éléments ont permis de sélectionner cette solution particulière, et mettez en avant en quoi elle convient spécifiquement au besoin client.  

## Schéma du réseau WoodyToys

Chaque service à son prope VLAN qui facilite l'agencement de adresse IP.
![grafik](https://user-images.githubusercontent.com/56824199/168843653-e3da8dcf-3ea4-4498-903d-1ade2f684175.png)
 


## Liste des tâches

    * Étape 1 : Configurer IIS. ...
    * Étape 2 : Télécharger les fichiers. ...
    * Étape 3 : Extraire les fichiers. ...
    * Étape 4 : Configuration d'Apache. ...
    * Étape 4 : modification de la racine de la page Web (facultatif) ...
    * Étape 5 : Test de votre installation. ...
    * Étape 6 : installation d'Apache en tant que service Windows.



## Sources

 * 1 https://kinsta.com/de/blog/nginx-vs-apache/ [10.05.2022]
 * 2 https://www.ionos.de/digitalguide/server/knowhow/nginx-vs-apache-ein-webserver-vergleich/ [10.05.2022]