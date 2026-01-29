# PHASE 1 - Portail sans IA

## Semaine 1 - Planification du projet (16/01 &rarr; 22/01)

### Objectifs : 
- Avoir une vision globale du projet
- Définir les objectifs, les contraintes et les livrables
- Structurer l'organisation du travail

### Tâches : 
- Rédiger le cahier des charges
- Construire le calendrier/plan détaillé
- Mettre en place le wiki GitHub
- Définir les besoins matériels

### Livrables : 
- Cahier des charges
- Calendrier / Plan détaillé

## Semaine 2 - TouchDesigner : bases (23/01 &rarr; 29/01)

### Objectifs : 
- Comprendre les bases de TouchDesigner
- Manipuler la webcam
- Créer un premier pipeline vidéo simple

### Tâches : 
- Installer TouchDesigner
- Explorer les familles d'opérateurs 
- Créer un projet simple (récupérer vidéo webcam)
- Tester affichage plein écran ? 
- Documenter les apprentissages dans le wiki

### Livrables : 
- fichier `.toe` affichant la webcam
- Notes sur TouchDesigner

## Semaine 3 - Transmission vidéo (30/01 &rarr; 05/02)

### Objectifs : 
- Tester plusieurs protocoles de transmission vidéo
- Choisir celui utilisé entre campus

### Tâches : 
- Tester NDI en local
- Chercher autres protocoles
- Comparer : latence, stabilité, facilité d'intégration
- Documenter les tests
- Choisir le protocole final

### Livrables : 
- Tableau comparatif 
- Décision du protocole

## Semaine 4 - Mise en place du flux vidéo : émission (06/02 &rarr; 12/02)

### Objectifs : 
- Construire le pipeline vidéo d'émission (output)
- Préparer un flux propre et stable
- Développer simultanément les deux projets TouchDesigner (Chicoutimi & Montréal)

### Tâches : 
- Créer pipeline commun pour les deux sites
- Tester l'envoi du flux vers ordi perso et/ou endpoint de test ? 
- Vérifier stabilité flux (latence, pertes, reconnexion)
- Documenter pipeline d'émission

### Livrables : 
- Pipeline d'émission fonctionnel sur les deux sites
- Flux vidéo envoyé correctement

## Semaine 5 - Récupération du flux vidéo : réception (13/02 &rarr; 19/02)

[C = site Chicoutimi ; M = site Montréal]

### Objectifs : 
- Apprendre à recevoir le flux vidéo émis
- Construire le pipeline vidéo de réception
- Tester la communication C &rarr; M et M &rarr; C séparément

### Tâches : 
- Créer pipeline réception
- Tester la réception du flux émis
- Ajuster le flux ? 
- Tester la latence
- Ajouter image statique si flux perdu
- Documenter le pipeline de réception

### Livrables : 
- Pipeline de réception fonctionnel sur les 2 sites
- Portail unidirectionnel fonctionnel (C &rarr; M ou M &rarr; C)

## Semaine 6 - Communication bidirectionnel (20/02 &rarr; 27/02)

### Objectifs : 

- Fusionner les pipelines d'émission et de réception
- Obtenir un portail bidirectionnel complet
- Tester les deux flux simultanément
- Ajouter un indicateur de statut flux ? (vert/rouge)
- Documenter les tests et les résultats

### Tâches : 
- Intégrer émission + réception dans un seul projet TouchDesigner par site
- Optimiser : latence, stabilité, reconnexion automatique

### Livrables : 

- Portail bidirectionnel complet
- Deux projets TouchDesigner synchronisés (Chicoutimi & Montréal)

## Semaine 7 - Relâche (02/03 &rarr; 06/03)

## Semaine 8 - Revue + Gestion des imprévus (09/03 &rarr; 15/03)

### Objectifs : 

- Faire le point sur le prototype fonctionnel 
- Mettre à jour la documentation
- Gérer les débordements / imprévus qui pourrait retarder le projet

### Tâches : 
- Revue complète du pipeline
- Correction des bugs
- Mise à jour du wiki
- Vérification du matériel pour la phase IA
- Préparation de la phase 2

### Livrables : 

- Portail bidirectionnel complet
- Documentation complète de la phase 1

# PHASE 2 - Avec IA

## Semaine 9 - Choix du modèle IA + tests (16/03 &rarr; 22/03)

### Objectifs : 

- Choisir le modèle IA
- Tester son intégration 

### Tâches : 
- Tester différents modèles d'IA
- Vérifier compatibilité TouchDesigner (Python)
- Choisir le modèle IA final
- Créer prototype minimal : Webcam &rarr; IA &rarr; affichage

### Livrables : 

- Prototype IA minimal 

## Semaine 10 - Intégration de l'IA dans TouchDesigner (23/03 &rarr; 29/03)

### Objectifs : 

- Intégrer le modèle d'IA dans le pipeline existant

### Tâches : 
- Connecter IA avec TouchDesigner
- Synchroniser IA + flux vidéos
- Tester performances
- Documenter l'intégration

### Livrables : 

- Pipeline intégrant IA + TouchDesigner

## Semaine 11 - Analyse avec IA (30/03 &rarr; 05/04)

### Objectifs : 

- Extraire des données utiles pour l'interaction

### Tâches : 

- Extraire : positions du corps, silhouettes, mouvements
- Tester interactions simples
- Documenter les résultats

### Livrables : 

- Pipeline IA &rarr; TouchDesigner fonctionnel

## Semaine 12 - IA générative (06/04 &rarr; 12/04)

### Objectifs : 

- Retranscrire/Traduire et/ou modifier du texte

### Tâches : 

- Afficher du texte écrit par l'utilisateur d'un site A au site B en passant par le modèle d'IA
- Tester plusieurs types visuels
- Choisir la/les version(s) finale(s)
- Documenter les tests

### Livrables : 

- Version artistique IA du portail 


## Semaine 13 - Optimisation & documentation (13/04 &rarr; 19/04)

### Objectifs : 

- Stabiliser et documenter

### Tâches : 

- Optimiser : latence, performance, pipeline
- Nettoyer les projets TouchDesigner
- Rédiger documentation finale et/ou Mettre à jour la documentation (wiki)

### Livrables : 

- Documentation complète
- Projet propre optimisé

## Semaine 14 - Tests finaux (20/04 &rarr; 26/04)

### Objectifs : 

- Tester le projet 

### Tâches : 

- Tests utilisateurs
- Tests en conditions réelles
- Ajustements finaux

### Livrables : 

- Portail IA final

## Semaine 15 - Gestion des imprévus (27/04 &rarr; 30/04)

### Objectifs : 

- Faire le point sur le prototype fonctionnel 
- Mettre à jour la documentation
- Gérer les débordements / imprévus qui pourrait retarder le projet

### Tâches : 

- Corrections finales
- Finalisation du wiki

### Livrables : 

- Prototype final
 
