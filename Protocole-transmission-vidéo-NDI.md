# Objectif

Mettre en place une transmission vidéo NDI entre 2 ordinateurs situés sur des réseaux différents en utilisant un réseau privé virtuel (VPN - Tailscale) afin de simuler un réseau local.

# Principe général
NDI fonctionne nativement uniquement sur un réseau local donc si les ordinateurs utilisés ne sont pas sur le même réseau local, cela risque de ne pas fonctionner.
La solution consiste donc à créer un réseau local virtuel entre les machines grâce à **Tailscale**, puis forcer NDI à communiquer via ce réseau.

# Installation de Tailscale (réseau local virtuel)

Sur les **deux ordinateurs**:
1. Télécharger Tailscale : https://tailscale.com/download
2. Installer l'application
3. Se connecter avec un même compte (Google / Microsoft / GitHub)

Une fois connecté, les 2 machines apparaissent dans la liste des appareils Tailscale.

<img width="691" height="219" alt="image" src="https://github.com/user-attachments/assets/fba5ba20-5c41-40fa-a97b-1a7ec0d0f729" />


# Vérification de la connexion

Dans l'interface Tailscale, chaque machine possède une adresse IP du type : `100.xxx.xxx.xxx`  

Pour tester la connexion, tapez la commande suivante dans un terminal : `ping <adresse-ip-tailscale>`  
S'il y a une réponse, c'est que la connexion fonctionne.


# Installation outils NDI

Sur les **deux ordinateurs**, télécharger et installer les outils NDI : https://ndi.video/tools/

# Configuration NDI pour fonctionner via Tailscale

NDI utilise normalement la découverte automatique du réseau local. Ce mécanisme ne fonctionne pas via VPN, il faut donc ajouter les sources manuellement.

## Ajouter les sources distantes

Sur **chaque ordinateur**, ouvrez NDI Tools > NDI Access Manager : 
<img width="1257" height="461" alt="image" src="https://github.com/user-attachments/assets/2b402ec9-7506-406c-8e9f-2ecfb5fd7b06" />

1. Allez dans External Sources
2. Cliquez sur +
3. Ajouter l'adresse IP Tailscale de l'autre ordinateur (type = NDI)

<img width="528" height="471" alt="image" src="https://github.com/user-attachments/assets/e1771798-692f-4f12-b9db-dcfbefdb23f6" />

## Redémarrage obligatoire

Après configuration, fermer puis relancer : NDI Tools, NDI Access Manager (et TouchDesigner si ouvert)

NDI recharge la configuration uniquement au démarrage.

# Utilisation du flux NDI

## Envoi du flux

Dans TouchDesigner : Ajouter un **NDI Out TOP** et activer la sortie NDI

## Vérification avec NDI Studio Monitor

Sur l'autre PC, ouvrer **NDI Studio Monitor** et sélectionner la source NDI correspondante.  
Si la configuration est correcte, le flux appraît.

## Réception dans TouchDesigner

Sur l'autre PC, ajouter un **NDI In TOP** et choisir la source NDI correspondante.  
La transmission vidéo est maintenant fonctionnelle.

