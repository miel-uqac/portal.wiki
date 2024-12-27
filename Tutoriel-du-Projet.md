L'objectif de ce projet est de créer un portail permettant de voir les personnes se trouvant dans les différents campus de l'UQAC.

# Étape 1 : Préparation et récupération des outils

## Matériel et outils requis :

- 2 Raspberry Pi 5 afin de tester le flux vidéo.

- Caméra compatible Raspberry Pi (comme le module RPi Camera).

- Une connexion Internet pour chaque Raspberry Pi.

## Ressources utiles :

- Un compte Google est nécessaire pour se connecter à Tailscale. Les détails de ce compte peuvent être trouvés dans la section "Ressources" du Wiki et le mot de passe sera fourni par Mr. Brun.


# Étape 2 : Mise en marche de Tailscale

## Qu'est-ce que Tailscale ?

Tailscale est un VPN morderne qui facilite la création de connexions sécurisées entre vos appareils, où qu’ils se trouvent. Conçu pour simplifier la gestion des réseaux privés en ligne, il permet aux appareils de communiquer directement entre eux. De plus, Tailscale offre une configuration simplifiée des connexions SSH, idéale pour administrer à distance des Raspberry Pi.


## Installation et connexion :

 - Si vous souhaiter installez Tailscale sur votre ordinateur ou votre smartphone vous pouvez également suivre les instructions suivantes.

- Rendez-vous sur le site officiel de Tailscale : https://tailscale.com/.

- Connectez-vous à Tailscale avec le compte Google.

- Une fois connecté, vous devriez voir les noms et adresses des appareils connectés au réseau VPN dans l'interface de Tailscale.

![image](https://github.com/user-attachments/assets/37b0c6ea-2a72-40b1-927a-06d8c615cce2)

Pour tester la connexion au VPN, sur chaque Raspberry Pi exécutez la commande : `tailscale status`

Vous devriez toujours voir les noms et adresses des machines. 

Pour installer Tailscale sur une Raspberry Pi, il faut entrer les commandes suivantes : 

- `curl -fsSL https://tailscale.com/install.sh | sh`

- `sudo tailscale up`


### Autre commande utile de Tailscale :

Voici quelques commandes pratiques pour gérer et tester votre réseau Tailscale :

- `tailscale up` : Active Tailscale sur l'appareil.

- `tailscale down` : Désactive temporairement Tailscale.

- `tailscale ip` : Affiche l'adresse IP Tailscale de l'appareil.

- `tailscale ping <hostname>` : Teste la connectivité avec un autre appareil du réseau Tailscale.

- `tailscale status` : Affiche l'état et la liste des appareils connectés au réseau Tailscale.


## Ressources supplémentaires de Tailscale :

Pour plus d'informations sur la configuration de Tailscale avec la Raspberry Pi, vous pouvez suivre ce second tutoriel : 
https://fleetstack.io/blog/install-tailscale-raspberry-pi

Si vous rencontrez des problèmes avec la connexion SSH vous pouvez également suivre ce tutoriel : 
https://tailscale.com/learn/how-to-ssh-into-a-raspberry-pi

# Étape 3 : Test de la Raspberry Pi 5

Vous trouverez sur le lien suivant, toute les informations concernant la caméra de la raspberry Pi: https://www.waveshare.com/wiki/RPi_Camera_(M).

Pour vérifier que la Raspberry Pi et la caméra fonctionnent correctement, exécutez cette commande : 

`sudo libcamera-hello -t 0` 

# Étape 4 : Configuration du flux vidéo

### 1. Configuration de la Raspberry Pi serveur :

Exécutez cette commande sur la Raspberry Pi qui servira de serveur :

`rpicam-vid -t 0 --inline --listen -o tcp://0.0.0.0:<port>`

-Remplacez <port> par un numéro de port, par exemple : 5000.

-Cette commande initialise le serveur de streaming vidéo.

### 2. Configuration de la Raspberry Pi récepteur :

Exécutez cette commande sur la Raspberry Pi récepteur :

`ffplay tcp://<ip-addr-of-server>:<port> -vf "setpts=N/30" -fflags nobuffer -flags low_delay -framedrop `

- Remplacez `<ip-addr-of-server>` par l'adresse IP de la Raspberry Pi serveur visible depuis Tailscale. 

- Utilisez le même numéro de port que celui configuré pour le serveur.


### 3. Problèmes potentiels : 
- Sur la Raspberry Pi serveur, si le flux ne s'affiche pas, il faut d'abord vérifier que la Raspberry Pi qui sert de client a bien lancé le visionnage. (Le serveur attend que le client regarde avant de lancer le flux vidéo)

- Si le flux vidéo ne s'affiche pas immédiatement sur la Raspberry Pi client, patientez quelques secondes pour permettre au flux de se stabiliser.

### Explications sur ffplay :

ffplay est un lecteur multimédia inclus avec le projet FFmpeg.

Il est conçu pour lire des fichiers et des flux audio ou vidéo en utilisant les puissantes capacités de décodage de FFmpeg. ffplay est souvent utilisé pour tester des flux en direct ou lire des fichiers multimédias sans nécessiter de configuration complexe.

* Voici quelques caractéristiques principales de ffplay :

- Lecture de flux en direct : Prend en charge les protocoles comme HTTP, RTSP, RTP et TCP pour lire des flux vidéo ou audio en temps réel.

- Interface simple : Dispose d'une interface minimaliste qui affiche directement la vidéo ou l'audio sans barre d'outils, idéale pour des usages techniques.

- Personnalisations avancées : Permet d'ajuster les paramètres vidéo, audio et réseau avec une grande flexibilité.

Pour plus de détails, consultez la documentation officielle : [Documentation FFmpeg - ffplay](https://ffmpeg.org/ffplay.html).

