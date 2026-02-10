# Mise en place des flux réception/émission NDI dans TouchDesigner

## Objectif

Mettre en place : 
- un flux vidéo émis en NDI
- un flux vidéo reçu et affiché en plein écran

Cette configuration permet d'envoyer un flux vidéo traité depuis un ordinateur vers un autre via NDI.

(Pour savoir comment mettre en place un protocole NDI entre 2 ordinateurs voir [Protocole transmission vidéo NDI](https://github.com/miel-uqac/portal/wiki/Protocole-transmission-vid%C3%A9o-NDI))

## Flux d'émission NDI

### 1. Capture de la vidéo

**VideoDeviceIn TOP** : permet de récupérer le flux de la webcam ou d'une caméra connectée. Ce flux constitue la source vidéo de départ

### 2. Traitement vidéo dans un Base Component

Un **Base Component** est utilisé pour structurer et encapsuler le traitement vidéo, ici on rajoute du texte sur la vidéo mais on peut des traitements supplémentaires.

**In TOP** : reçoit le flux provenant du VideoDeviceIn dans notre pipeline. C'est le point d'entrée du flux dans le composant.  
**Text DAT** : contient le texte à afficher sur la vidéo. Ce DAT est utilisé comme source de texte dynamique.  
**Text TOP** : permet d'ajouter le texte sur la vidéo et permet également de le personnaliser (changement de couleur, de police, position du texte, etc.)  
**Out TOP** : renvoie le flux traité vers l'extérieur du composant. C'est le point de sortie qui nous permet de récupérer le flux en dehors du composant.

### 3. Envoi du flux en NDI

Une fois le flux traité, on peut le diffuser.  

**NDI Out TOP** : encode et diffuse le flux vidéo en NDI sur le réseau. Il est connecté à la sortie du Base Component. Il faut donner un nom à cette source NDI afin de la récupérer plus tard.  

Le flux est maintenant disponible pour tout récepteur NDI.  

## Flux de réception NDI

### 1. Réception du flux

**NDI In TOP** : permet de récupérer un flux NDI disponible sur le réseau. Pour cela il faut sélectionner le nom du flux NDI émis. Une fois connecté, le flux vidéo apparaît.

### 2. Affichage plein écran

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
