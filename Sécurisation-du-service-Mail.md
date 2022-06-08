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


>

> > * Contre-mesures

# Choix des contre-mesures et justification.

# Identification des risques résiduels (non-couverts par des contre-mesures)