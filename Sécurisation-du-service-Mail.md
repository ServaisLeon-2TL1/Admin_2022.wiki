# Identification des risques

* Pas de DKIM
> L'absence de configuration DKIM permet de falsifier l'expéditeur ou le contenu des e-mails.

> > * Contre-mesures
Configuration de DKIM sur le serveur DNS ! Activation également DMARC (Domain-Based Message Validation, Reporting, and Conformance), pour pouvoir décider de ce qu'il convient de faire si un e-mail identifié provient d'un expéditeur non autorisé ou si son contenu a été falsifié.

* Pas de chiffrement Mail

> Sans cryptage, votre e-mail est envoyé en texte clair. Une attaque de type "man-in-the-middle" le lira probablement ou le manipulera.

> > * Contre-mesures
Implémentation de TLS comme norme minimale pour une communication par e-mail sécurisée. Egalement un cryptage de bout en bout via S/MIME ou PGP, car cela protège les messages électroniques de l'expéditeur au destinataire.

* Des certificat signé soi même

* Le chargement automatique de contenu externe est activer

* Validation de utilisateur SMTP

* Erreur dans le record SPF

* SPAM



# Choix des contre-mesures et justification.

# Identification des risques résiduels (non-couverts par des contre-mesures)