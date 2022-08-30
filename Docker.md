## Construire un Dockerfile et créer une image Docker répondant à un besoin

* Pour construire une image docker il suffit der créér un fichier qui s'appele "dockerfile" et taper cette commande dans le dossier où ce trouve le dockerfile:`sudo docker build -t dnsexterne .` 

## Démarrer et inspecter un container docker

* Pour voir quel image docker sont lancer:
![grafik](https://user-images.githubusercontent.com/56824199/187405611-2f9878d0-90c8-4008-886f-50fa3389e5f1.png)

* Pour inspecter un docker et rentrer dedans:`docker exec -it busy_allen /bin/bash`

* Pour démarrer une image docker et ouvrir les bons ports pour l'image docker pour qu'il pouisse fonctionner correctement.
`sudo docker run -dit -p 53:53/udp dnsexterne`

