# Analyse du service WEB

Responsable : Léon Servais

Statut de l'étape : en cours de réalisation

## Besoins techniques 

Woodytoys souhaite avoir un site web vitrine avec l'adress suivante: www.woodytoys.be, tout le monde peux la voir. Et un deuxième site avec l'adress suivante b2b.woodytoys.be pour ces clients car celle si sera connecter à une base de données.

* Configuration du DNS pour résolver l'adresse du site web
* Un logiciel pour configurer la base de données
* Que le tout soit connecter à internet

## Identification et comparaison des solutions possibles

Il existe deux solutions très connus possibles. Apache et NGINX, les deux sont gratuits. Ici en dessous vous trouvez une liste comparatif:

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

<Lien permettant l'affichage du schéma global>

Présenter et justifier l'agencement des éléments de ce service spécifique dans le schéma réseau global de l'infrastructure telle qu'elle pourrait être déployée dans l'entreprise.  


## Liste des tâches

Présentation des tâches à effectuer pour configurer le service.  Le responsable de la configuration coche les cases réalisées au fur et à mesure de l'avancement.  

Ex : 

- [] Installer le serveur, 
- [] Limiter les requêtes aux clients internes
- [] Ecrire le fichier de zone
- [] Connecter la base de données au serveur web
- [] ... 
