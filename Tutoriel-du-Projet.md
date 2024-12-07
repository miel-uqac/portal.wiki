L'objectif de ce projet est de crée un portail permettant de voir les personnes se trouvant dans les différents universités de l'UQAC.

# Étape 1 : Préparation et récupération des outils

## Matériel et outils requis :

- 2 Raspberry Pi 5 afin de testé le flux vidéo.

- Caméra compatible Raspberry Pi (comme le module RPi Camera).

- Connexion Internet pour chaque Raspberry Pi.

- Un ordinateur ou un téléphone pour accéder à Tailscale.

## Comptes et ressources :

- Un compte Google est nécessaire pour se connecter à Tailscale. Les détails de ce compte peuvent être trouvés dans la section "Ressources" du Wiki et le mot de passe sera fourni par Mr. Brun.


# Étape 2 : Mise en marche de Tailscale

## Qu'est-ce que Tailscale ?

Tailscale est un VPN qui simplifie et sécurise les connexions entre appareils. Il permet également de configurer facilement des connexions SSH pour gérer les Raspberry Pi à distance.

##  Installation et connexion :

- Rendez-vous sur le site officiel de Tailscale : https://tailscale.com/.

- Installez Tailscale sur l'appareil de votre choix (ordinateur ou smartphone) ainsi que sur les deux Raspberry Pi 5.

- Connectez-vous à Tailscale avec le compte Google.

- Une fois connecté, vous devriez voir les noms et adresses des appareils connectés au réseau VPN dans l'interface de Tailscale.

![image](https://github.com/user-attachments/assets/37b0c6ea-2a72-40b1-927a-06d8c615cce2)

Pour testé la connexion au VPN, sur la Raspberry Pi effectué la commande suivante : `tailscale status`

Vous devriez toujours voir les noms et adresses des machines. 

Ressources supplémentaires :

Pour plus d'informations sur la configuration de Tailscale et Raspberry Pi, consultez ce second tutoriel : 
https://fleetstack.io/blog/install-tailscale-raspberry-pi

# Étape 3 : Test de la raspberry Pi

Installez les drivers de la caméra en suivant les instructions sur cette page : https://www.waveshare.com/wiki/RPi_Camera_(M).

Pour vérifier que la Raspberry Pi et la caméra fonctionnent correctement, exécutez cette commande : : `sudo libcamera-hello -t 0` 

# Étape 4 : Configuration du flux vidéo

1. Configuration de la Raspberry Pi serveur :

Exécutez cette commande sur la Raspberry Pi qui servira de serveur (celle qui capte le flux vidéo) :

`rpicam-vid -t 0 --inline --listen -o tcp://0.0.0.0:<port>`

-Remplacez <port> par un numéro de port, par exemple : 5000.

-Cette commande initialise le serveur de streaming vidéo.


2. Configuration de la Raspberry Pi ou du récepteur client :
Exécutez cette commande sur la Raspberry Pi ou l'appareil destiné à recevoir le flux :

`ffplay tcp://<ip-addr-of-server>:<port> -vf "setpts=N/30" -fflags nobuffer -flags low_delay -framedrop `

- Remplacez `<ip-addr-of-server>` par l'adresse IP de la Raspberry Pi serveur visible depuis Tailscale. 

- Utilisez le même numéro de port que celui configuré pour le serveur.


3. Problèmes potentiels : 
- Si le flux vidéo ne s'affiche pas immédiatement, patientez quelques secondes pour permettre au flux de se stabiliser.

- Assurez-vous que les ports utilisés ne sont pas bloqués par un pare-feu.

