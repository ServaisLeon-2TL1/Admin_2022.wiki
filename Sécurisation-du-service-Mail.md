# Identification des risques

### Pas de DKIM
> L'absence de configuration DKIM permet de falsifier l'expéditeur ou le contenu des e-mails.

> > * Contre-mesures: 
Configuration de DKIM sur le serveur DNS ! Activation également DMARC (Domain-Based Message Validation, Reporting, and Conformance), pour pouvoir décider de ce qu'il convient de faire si un e-mail identifié provient d'un expéditeur non autorisé ou si son contenu a été falsifié.

### Pas de chiffrement Mail

> Sans cryptage, votre e-mail est envoyé en texte clair. Une attaque de type "man-in-the-middle" le lira probablement ou le manipulera.

> > * Contre-mesures: 
Implémentation de TLS comme norme minimale pour une communication par e-mail sécurisée. Egalement un cryptage de bout en bout via S/MIME ou PGP, car cela protège les messages électroniques de l'expéditeur au destinataire.

### Des certificat signé soi même

> Le serveur de messagerie entrant ne fait pas confiance au certificat, de sorte que le cryptage TLS n'est pas utilisé ou fiable. Lorsque vous ouvrez le site Web du système de messagerie (OWA), les utilisateurs reçoivent un avertissement relatif au certificat.

> > * Contre-mesures: 
En général, un certificat provenant d'une autorité de certification externe est utilisé pour permettre aux utilisateurs et aux serveurs de vérifier l'identité du système de messagerie.

### Le chargement automatique de contenu externe est activer

> Par exemple, le code intégré dans les courriers électroniques HTML peut être utilisé pour recharger un code malveillant depuis Internet.

> > * Contre-mesures: 
Pour empêcher le "téléchargement" de virus et d'autres logiciels malveillants par le biais du courrier électronique entrant, désactivez le rechargement automatique du contenu externe dans tous les clients de messagerie.

### Validation de utilisateur SMTP

> Pour la vérification de l'adresse électronique, vous pouvez lire et vérifier le destinataire ou l'adresse électronique du courriel. Par conséquent, un attaquant peut utiliser ces informations pour lancer une attaque de phishing ciblée.

> > * Contre-mesures: 
La validation d'adresse doit être bloquée et signalée par le gateway de messagerie. Configurer l'interrogation d'une seule adresse IP sur un gateway de messagerie. Si plus de 10 rêquetes bloquer l'expediteur.

### Erreur dans le record SPF

> Les serveurs de messagerie externes peuvent envoyer des e-mails (spoofing) avec le domaine comme expéditeur.

> > * Contre-mesures:
Ajouter un record correct de SPF dans le fichier DNS.


* SPAM

> Consiste par la réception de mail non voulu, souvent rempli de pub. Si le serveur mail est mal configuré il actera comem serveur relais qui à comme conséquences qu'il sera banni par d'autre serveur.

> > * Contre-mesures: 
Installer des plateforme comme SpamAssasin et les configurer correctement.

# Contre-mesures mise en place

## SPF

* SPF (Sender Policy Framework) est une méthode de protection contre le spam basée sur l'autorisation de l'expéditeur de l'e-mail. L'enregistrement SPF est une information supplémentaire dans les paramètres DNS de votre domaine. Elle définit quels serveurs de messagerie sont autorisés à envoyer des e-mails. Ca veut dire que juste mon serveur avec l'IP "51.68.172.249" peut envoyer des mail pour ce domaine:

> Test

![grafik](https://user-images.githubusercontent.com/56824199/186470145-f8d4682f-f00c-4ea9-b83b-36c1f20599b1.png)



## DMARC

* DMARC est l'acronyme de "domain-based message authentication, reporting, and compliance". Elle est conçue pour réduire les abus de courrier électronique. Cette technologie s'appuie sur les spécifications DKIM (Domain Keys Identified Mail) et SPF (Sender Policy Framework). 
Les politiques DMARC vous permettent de spécifier que le courrier électronique doit être protégé par les méthodes SPF (Sender Policy Framework) et DKIM (DomainKeys Identified Mail). En outre, vous pouvez utiliser cette politique pour définir la manière dont les destinataires traitent les messages électroniques en fonction des résultats des vérifications DKIM et SPF, et la manière dont les propriétaires de domaines sont informés des abus.

> Test

![grafik](https://user-images.githubusercontent.com/56824199/186470378-ced89497-07f6-44f8-8722-8474554e7cf7.png)



## DKIM

> Test
![grafik](https://user-images.githubusercontent.com/56824199/186469926-d4a47f00-f1ed-4ad6-9a5c-208a1d475c80.png)



> Test
![grafik](https://user-images.githubusercontent.com/56824199/172688834-e3b9845c-dfc6-43e0-913e-0167a8911e98.png)

## SpamAssasin

* Le filtre SpamAssassin effectue une analyse du contenu des e-mails entrants. Des points de pénalité sont attribués pour les caractéristiques qui indiquent un spam. Plus un e-mail reçoit de points de pénalité, plus la probabilité qu'il s'agisse d'un spam est élevée. 
À partir d'un score de 5, l'objet d'un e-mail est marqué [SPAM].  À partir d'un score de 20, un e-mail est directement supprimé du serveur. 

> Test
![grafik](https://user-images.githubusercontent.com/56824199/186469099-c67da00b-31b8-4e12-8954-79cad6554b24.png)

![grafik](https://user-images.githubusercontent.com/56824199/186467610-26741d96-33d2-4351-9df7-15d6abe3edb2.png)


## PTR

* Les enregistrements PTR correspondent aux contraire des enregistrements A. Au lieu d'associer un nom de domaine à une adresse IP, l'inverse est fait. Par conséquent, les enregistrements PTR permettent le reverse DNS.

> Test

## SSL/TLS

* Pour le chiffrement de la communication j'ai utiliser des certificat SSL/TLS.

> Test

![grafik](https://user-images.githubusercontent.com/56824199/186470527-efb22aff-c8c6-4ffb-97cd-c2411be46b39.png)


## Le serveur SMTP n’accepte de relayer que les mails de l’entreprise (non open-relay)

* 

> Test 
![grafik](https://user-images.githubusercontent.com/56824199/172692788-c467ab1c-9124-4542-a9b8-08eb88d15a70.png)









# Identification des risques résiduels (non-couverts par des contre-mesures)

* Les employer doivent être formés à l'utilisation correcte des adresses mails. Ils ne doivent pas cliquer sur n'importe quoi ou télécharger n'importe quoi.

## Sources

* [1] "Gregor Longariva ", http://www.postfix.org/linuxmag.200006/postfix.html [08.06.2022]
* [2] "Ionos Wiki", "Spam-Versand vermeiden mit SPF-Record", https://www.ionos.de/hilfe/domains/mailserver-und-verwandte-records-konfigurieren/spam-versand-vermeiden-mit-spf-record/ [08.06.2022]
* [3] "Ionos Wiki", "DMARC-Record für eine Domain konfigurieren",https://www.ionos.de/hilfe/domains/mailserver-und-verwandte-records-konfigurieren/dmarc-record-fuer-eine-domain-konfigurieren/ [08.06.2022]