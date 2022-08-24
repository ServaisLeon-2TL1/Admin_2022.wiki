# Identification des risques

### Domain-Spoofing

> Les pirates tentent de camoufler au mieux leurs messages afin d'inciter la victime potentielle à cliquer de manière décisive. Il s'agit notamment de tromper le destinataire en insérant un faux domaine dans l'en-tête de l'e-mail. Ainsi, le mail semble provenir de son propre employeur, de la banque de l'entreprise ou d'une autre source fiable. 

### Phishing

> C'est l'envoi de faux mails destinés à inciter les gens à tomber dans le piège d'une fraude. Les mails de phishing visent souvent à ce que les utilisateurs révèlent des informations financières, des données d'accès ou d'autres données sensibles.

### Distribution de logiciels malveillants

> Depuis que les applications de messagerie électronique prennent en charge les pièces jointes, ces dernières sont utilisées pour diffuser des logiciels malveillants. Et depuis que les applications de messagerie électronique prennent en charge le contenu exécutable, comme c'est le cas sur le Web, les pirates ont appris à l'utiliser pour eux-mêmes et pour diffuser du code malveillant.

### Spamming

> Le terme "spamming" vient du terme anglais "spam" qui signifie "pourrir". Le spamming désigne un processus par lequel des messages non souhaités sont transmis (généralement par mail).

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



## SpamAssasin

* Le filtre SpamAssassin effectue une analyse du contenu des e-mails entrants. Des points de pénalité sont attribués pour les caractéristiques qui indiquent un spam. Plus un e-mail reçoit de points de pénalité, plus la probabilité qu'il s'agisse d'un spam est élevée. 
À partir d'un score de 5, l'objet d'un e-mail est marqué [SPAM].

> Test
![grafik](https://user-images.githubusercontent.com/56824199/186469099-c67da00b-31b8-4e12-8954-79cad6554b24.png)

![grafik](https://user-images.githubusercontent.com/56824199/186467610-26741d96-33d2-4351-9df7-15d6abe3edb2.png)


## PTR

* Les enregistrements PTR correspondent aux contraire des enregistrements A. Au lieu d'associer un nom de domaine à une adresse IP, l'inverse est fait. Par conséquent, les enregistrements PTR permettent le reverse DNS.

![grafik](https://user-images.githubusercontent.com/56824199/186537728-5ee1d55c-944f-4f02-bd14-a503a8403f19.png)


## SSL/TLS

* Pour le chiffrement de la communication j'ai utiliser des certificat SSL/TLS.

> Test

![grafik](https://user-images.githubusercontent.com/56824199/186470527-efb22aff-c8c6-4ffb-97cd-c2411be46b39.png)


## Le serveur SMTP n’accepte de relayer que les mails de l’entreprise (non open-relay)

* 
![grafik](https://user-images.githubusercontent.com/56824199/186537904-b82dc2c2-3637-4455-8c2f-135487657f22.png)


> Test 
![grafik](https://user-images.githubusercontent.com/56824199/172692788-c467ab1c-9124-4542-a9b8-08eb88d15a70.png)









# Identification des risques résiduels (non-couverts par des contre-mesures)

* Les employer doivent être formés à l'utilisation correcte des adresses mails. Ils ne doivent pas cliquer sur n'importe quoi ou télécharger n'importe quoi.

## Sources

* [1] "Gregor Longariva ", http://www.postfix.org/linuxmag.200006/postfix.html [08.06.2022]
* [2] "Ionos Wiki", "Spam-Versand vermeiden mit SPF-Record", https://www.ionos.de/hilfe/domains/mailserver-und-verwandte-records-konfigurieren/spam-versand-vermeiden-mit-spf-record/ [08.06.2022]
* [3] "Ionos Wiki", "DMARC-Record für eine Domain konfigurieren",https://www.ionos.de/hilfe/domains/mailserver-und-verwandte-records-konfigurieren/dmarc-record-fuer-eine-domain-konfigurieren/ [08.06.2022]