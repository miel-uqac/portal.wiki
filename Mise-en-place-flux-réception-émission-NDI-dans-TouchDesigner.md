# Mise en place des flux réception/émission NDI dans TouchDesigner

## Objectif

Mettre en place : 
- un flux vidéo émis en NDI
- un flux vidéo reçu et affiché en plein écran

Cette configuration permet d'envoyer un flux vidéo traité depuis un ordinateur vers un autre via NDI.

(Pour savoir comment mettre en place un protocole NDI entre 2 ordinateurs voir [Protocole transmission vidéo NDI](https://github.com/miel-uqac/portal/wiki/Protocole-transmission-vid%C3%A9o-NDI))

## Flux d'émission NDI

<img width="1050" height="259" alt="{FFD6B5DF-4897-4283-94FD-1D01247F2117}" src="https://github.com/user-attachments/assets/21a3b138-cac8-4bbc-ad49-c1e1a9f84cfa" />

### 1. Capture de la vidéo

<img width="720" height="184" alt="{3B07F2CA-881F-4591-B4C9-E2D0D6FB7432}" src="https://github.com/user-attachments/assets/ed2907a6-be5d-4eb6-bba6-57750eb03dd1" />

**VideoDeviceIn TOP** : permet de récupérer le flux de la webcam ou d'une caméra connectée. Ce flux constitue la source vidéo de départ

### 2. Traitement vidéo dans un Base Component

<img width="713" height="221" alt="{AD9FA0D5-8748-45F7-A876-6F2B64A32640}" src="https://github.com/user-attachments/assets/e862824e-cc54-441c-8772-60c8ec85b51d" />

Un **Base Component** est utilisé pour structurer et encapsuler le traitement vidéo, ici on rajoute du texte sur la vidéo mais on peut des traitements supplémentaires.

<img width="1121" height="634" alt="{C4DE875C-DD50-4C8E-988C-C8A7BAE14837}" src="https://github.com/user-attachments/assets/b3a708cf-9d36-4121-b6be-72e32fd67dd3" />

**In TOP** : reçoit le flux provenant du VideoDeviceIn dans notre pipeline. C'est le point d'entrée du flux dans le composant.  
**Text DAT** : contient le texte à afficher sur la vidéo. Ce DAT est utilisé comme source de texte dynamique.  
**Text TOP** : permet d'ajouter le texte sur la vidéo et permet également de le personnaliser (changement de couleur, de police, position du texte, etc.)  
**Out TOP** : renvoie le flux traité vers l'extérieur du composant. C'est le point de sortie qui nous permet de récupérer le flux en dehors du composant.

### 3. Envoi du flux en NDI

<img width="734" height="204" alt="{C2DEF45B-D0E0-45E4-BEEB-9059C0DFF28B}" src="https://github.com/user-attachments/assets/564f49d8-3443-4c89-91f1-5716d6aaea2e" />

Une fois le flux traité, on peut le diffuser.  

**NDI Out TOP** : encode et diffuse le flux vidéo en NDI sur le réseau. Il est connecté à la sortie du Base Component. Il faut donner un nom à cette source NDI afin de la récupérer plus tard.  

Le flux est maintenant disponible pour tout récepteur NDI.  

## Flux de réception NDI

<img width="1016" height="245" alt="{9EDAB541-6BC3-431A-B45F-BDD972CF57FE}" src="https://github.com/user-attachments/assets/83451e99-9ec3-4631-afca-e5b8399bf5a1" />

### 1. Réception du flux

<img width="1019" height="287" alt="{0B5F4CC6-CEEF-4000-827A-5DE4EB8390AF}" src="https://github.com/user-attachments/assets/2ffe480a-ccde-4d74-b5d3-0bb32cf3886b" />

**NDI In TOP** : permet de récupérer un flux NDI disponible sur le réseau. Pour cela il faut sélectionner le nom du flux NDI émis. Une fois connecté, le flux vidéo apparaît.

### 2. Affichage plein écran

<img width="1023" height="308" alt="{9D8EC361-8EA4-4001-8554-5776FE404396}" src="https://github.com/user-attachments/assets/d5471b1d-9f9a-4882-82ec-ae1421be1f39" />

**Null TOP** est placé après NDI In, c'est une bonne pratique standard dans TouchDesigner.  
**Window COMP** : permet d'afficher le flux dans une fenêtre dédiée (avec la possibilité de personnaliser la fenêtre). Il permet notamment d'afficher la réception vidéo en grand écran.

## Résultat  

Voici le pipeline complet : 

### Emetteur
- Capture caméra
- Traitement vidéo
- Diffusion flux NDI

### Récepteur
- Récupération flux NDI
- Affichage plein écran

Cette architecture est modulaire et stable.
