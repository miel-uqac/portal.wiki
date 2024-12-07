L'objectif de ce projet est de crée un portail permettant de voir les personnes se trouvant dans les différents universités de l'UQAC.

# étape 1 : Récupération des outils

Nous avons crée un compte Google qui se trouve dans la partie Ressources, le mot de passe sera fourni par Mr. Brun.

# étape 2 : Mise en marche de Tailscale
lien vers Tailscale  : https://tailscale.com/
Tailscale est un VPN conçu pour rendre les connexions entre appareils simples, sécurisées et faciles à gérer. Il permet également de mettre en SSH les raspberry Pi si besoin. 

Pour l'utiliser, il suffit de l'installer sur l'appareil de votre choix (ordinateur ou téléphone). Puis se connecter avec le compte Google. 
Lorsque la connexion est réussi vous devriez voir les noms et adresses des machines connectés au VPN. 

![image](https://github.com/user-attachments/assets/37b0c6ea-2a72-40b1-927a-06d8c615cce2)


Pour testé la connexion au VPN, sur la Raspberry Pi effectué la commande suivante : tailscale status
Vous devriez toujours voir les noms et adresses des machines. 

# étape 3 : Test de la raspberry Pi

Les différentes commandes utiles pour la raspberry Pi se trouve sur ce lien : https://www.waveshare.com/wiki/RPi_Camera_(M) 

Pour tester que la raspberry Pi 5 fonctionne correctement vous pouvez effectué cette commande : sudo libcamera-hello -t 0
Cette commande permet de prendre une photo. 

## Passons à présent au flux vidéo. 

1. Nous recommandions d'utiliser les commandes de TCP pour avoir un flux vidéo fluide. 
Sur la Raspberry Pi 5 servant de serveur rentrer la commande suivante : rpicam-vid -t 0 --inline --listen -o tcp://0.0.0.0:<port>
Pour nos tests nous avons pris le port 5000.

2. Sur la seconde Raspberry Pi 5 ou sur votre récepteur utilisé plutôt cette commande : 
ffplay tcp://<ip-addr-of-server>:<port> -vf "setpts=N/30" -fflags nobuffer -flags low_delay -framedrop

3. Il se peut que le flux vidéo ne se lance pas toute suite, cela peut arrivé il faut alors patienter quelque instants le temps que flux vidéo arrive. 




