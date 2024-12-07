L'objectif de ce projet est de crée un portail permettant de voir les personnes se trouvant dans les différents universités de l'UQAC.

# Étape 1 : Préparation et récupération des outils

* Matériel et outils requis :

- 2 Raspberry Pi 5 afin de testé le flux vidéo.

- Caméra compatible Raspberry Pi (comme le module RPi Camera).

- Connexion Internet pour chaque Raspberry Pi.

- Un ordinateur ou un téléphone pour accéder à Tailscale.

* Comptes et ressources :

- Un compte Google est nécessaire pour se connecter à Tailscale. Les détails de ce compte peuvent être trouvés dans la section "Ressources" du Wiki et le mot de passe sera fourni par Mr. Brun.


# étape 2 : Mise en marche de Tailscale

*Qu'est-ce que Tailscale ?

Tailscale est un VPN qui simplifie et sécurise les connexions entre appareils. Il permet également de configurer facilement des connexions SSH pour gérer les Raspberry Pi à distance.

* Installation et connexion :

- Rendez-vous sur le site officiel de Tailscale : https://tailscale.com/.

- Installez Tailscale sur l'appareil de votre choix (ordinateur ou smartphone) ainsi que sur les deux Raspberry Pi 5.

- Connectez-vous à Tailscale avec le compte Google.

- Une fois connecté, vous devriez voir les noms et adresses des appareils connectés au réseau VPN dans l'interface de Tailscale.

![image](https://github.com/user-attachments/assets/37b0c6ea-2a72-40b1-927a-06d8c615cce2)


Pour testé la connexion au VPN, sur la Raspberry Pi effectué la commande suivante : tailscale status
Vous devriez toujours voir les noms et adresses des machines. 

# étape 3 : Test de la raspberry Pi

Les différentes commandes utiles pour la raspberry Pi se trouve sur ce lien : https://www.waveshare.com/wiki/RPi_Camera_(M) 

Pour tester que la raspberry Pi 5 fonctionne correctement vous pouvez effectué cette commande : `sudo libcamera-hello -t 0` 

## Passons à présent au flux vidéo. 

1. Nous recommandions d'utiliser les commandes de TCP pour avoir un flux vidéo fluide. 
Sur la Raspberry Pi 5 servant de serveur rentrer la commande suivante : `rpicam-vid -t 0 --inline --listen -o tcp://0.0.0.0:<port>`
Pour nos tests nous avons pris le port 5000.

2. Sur la seconde Raspberry Pi 5 ou sur votre récepteur utilisé plutôt cette commande : 
`ffplay tcp://<ip-addr-of-server>:<port> -vf "setpts=N/30" -fflags nobuffer -flags low_delay -framedrop `

3. Il se peut que le flux vidéo ne se lance pas toute suite, cela peut arrivé il faut alors patienter quelque instants le temps que flux vidéo arrive. 




