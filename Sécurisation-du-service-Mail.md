# Identification des risques

### Pas de DKIM
> L'absence de configuration DKIM permet de falsifier l'expéditeur ou le contenu des e-mails.

> > * Contre-mesures
Configuration de DKIM sur le serveur DNS ! Activation également DMARC (Domain-Based Message Validation, Reporting, and Conformance), pour pouvoir décider de ce qu'il convient de faire si un e-mail identifié provient d'un expéditeur non autorisé ou si son contenu a été falsifié.

### Pas de chiffrement Mail

> Sans cryptage, votre e-mail est envoyé en texte clair. Une attaque de type "man-in-the-middle" le lira probablement ou le manipulera.

> > * Contre-mesures
Implémentation de TLS comme norme minimale pour une communication par e-mail sécurisée. Egalement un cryptage de bout en bout via S/MIME ou PGP, car cela protège les messages électroniques de l'expéditeur au destinataire.

### Des certificat signé soi même

> Le serveur de messagerie entrant ne fait pas confiance au certificat, de sorte que le cryptage TLS n'est pas utilisé ou fiable. Lorsque vous ouvrez le site Web du système de messagerie (OWA), les utilisateurs reçoivent un avertissement relatif au certificat.

> > * Contre-mesures
En général, un certificat provenant d'une autorité de certification externe est utilisé pour permettre aux utilisateurs et aux serveurs de vérifier l'identité du système de messagerie.

### Le chargement automatique de contenu externe est activer

> Par exemple, le code intégré dans les courriers électroniques HTML peut être utilisé pour recharger un code malveillant depuis Internet.

> > * Contre-mesures
Pour empêcher le "téléchargement" de virus et d'autres logiciels malveillants par le biais du courrier électronique entrant, désactivez le rechargement automatique du contenu externe dans tous les clients de messagerie.

### Validation de utilisateur SMTP

> Pour la vérification de l'adresse électronique, vous pouvez lire et vérifier le destinataire ou l'adresse électronique du courriel. Par conséquent, un attaquant peut utiliser ces informations pour lancer une attaque de phishing ciblée.

> > * Contre-mesures
La validation d'adresse doit être bloquée et signalée par le gateway de messagerie. Configurer l'interrogation d'une seule adresse IP sur un gateway de messagerie. Si plus de 10 rêquetes bloquer l'expediteur.

### Erreur dans le record SPF

> Les serveurs de messagerie externes peuvent envoyer des e-mails (spoofing) avec le domaine comme expéditeur.

> > * Contre-mesures
Ajouter un record correct de SPF dans le fichier DNS.


* SPAM

> Consiste par la réception de mail non voulu, souvent rempli de pub. Si le serveur mail est mal configuré il actera comem serveur relais qui à comme conséquences qu'il sera banni par d'autre serveur.

> > * Contre-mesures
Installer des plateforme comme SpamAssasin et les configurer correctement.

# Contre-mesures mise en place

## SPF

* SPF (Sender Policy Framework) est une méthode de protection contre le spam basée sur l'autorisation de l'expéditeur de l'e-mail. L'enregistrement SPF est une information supplémentaire dans les paramètres DNS de votre domaine. Elle définit quels serveurs de messagerie sont autorisés à envoyer des e-mails. Ca veut dire que juste mon serveur avec l'IP "176.96.231.180" peut envoyer des mail pour ce domaine:
![grafik](https://user-images.githubusercontent.com/56824199/172687418-b5ef8359-9a42-4711-b93d-014748ccf50e.png)

### Test

![grafik](https://user-images.githubusercontent.com/56824199/172687635-ad5b1888-2098-4819-8cb7-2efb005286c8.png)







# Identification des risques résiduels (non-couverts par des contre-mesures)

## Sources

"Gregor Longariva ", http://www.postfix.org/linuxmag.200006/postfix.html [08.06.2022]