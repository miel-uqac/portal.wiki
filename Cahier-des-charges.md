# Cahier des charges

## 1. Contexte du projet

Dans le cadre du cours 8INF309, ce projet vise à concevoir un **portail virtuel architectural** reliant le site de l'UQAC à Chicoutimi et l'école du NAD à Montréal.  
L'objectif est de créer une installation permettant une **interaction en temps réel entre les deux lieux**, combinant vidéo, son, intelligence artificielle et effets physiques.  
Le projet est réalisé de manière autonome en collaboration avec l'école du NAD sur une période de 14 semaines et est suivi par l'enseignant Damien Brun.

## 2. Objectif général du projet

L'objectif principal du projet est de concevoir, réaliser et documenter un prototype fonctionnel d'un portail virtuel architectural entre deux sites (Chicoutimi <-> Montréal) permettant une interaction en temps réel.

## 3. Hypothèses de départ

- Les deux sites disposent d'un **espace physique** adapté à l'installation du portail
- Le matériel audiovisuel requis (webcams, écrans, etc.) est disponible ou accessible
- Le réseau institutionnel permet l'utilisation d'un protocole de transmission vidéo adapté
- TouchDesigner est compatible avec les systèmes utilisés et les besoins du projet
- L'intégration d'un modèle d'IA léger est réalisable en temps réel.

## 4. Objectifs spécifiques

- Comprendre les **bases de TouchDesigner** et construire un pipeline vidéo fonctionnel
- Tester et sélectionner un **protocole de transmission vidéo adapté** entre deux sites
- Concevoir un portail immersif incluant une **communication bidirectionnelle**
- Mettre en place un modèle d'IA capable d'analyser des silhouettes, poses ou mouvements
- Exploiter les données IA pour **générer des effets artistiques et/ou interactifs**
- Implémenter une IA intermédiaire capable de **transcrire et/ou traduire la parole entre deux sites**
- **Fusionner IA et TouchDesigner** dans un pipeline cohérent et performant
- Documenter l'ensemble de la démarche, des choix techniques et des résultats

## 5. Fonctionnalités obligatoires

Le prototype final doit obligatoirement inclure les fonctionnalités suivantes : 

### Phase 1 - Portail sans IA

- Capture vidéo via webcam
- Transmission vidéo entre 2 sites (protocole à définir)
- Communication bidirectionnelle stable

### Phase 2 - Portail avec IA

- Pipeline IA + TouchDesigner intégré et fonctionnel
- Extraction de données utiles pour l'interaction
- Transcription/Traduction automatique (extrait son d'un site à l'aide d'un micro, convertit en texte, affiche sur l'autre site)

## 6. Fonctionnalités optionnelles (si le temps le permet)

- Effets physiques : lumières, ambiance, brouillard, etc.
- Effets artistiques générés par l'IA
- Analyse IA en temps réel (silhouettes, poses, mouvements) -> Reconnaissance de mouvements ?
- Mini-jeux interactifs entre les 2 sites 

## 7. Utilisateurs visés

Le portail est destiné : 
- aux personnes étudiantes, enseignantes et chercheuses
- aux visiteurs des campus
- à des groupes souhaitant interagir entre sites

Aucune connaissance technique n'est requise pour utiliser le portail.

## 8. Contraintes du projet

Le projet doit respecter les contraintes suivantes : 
- Utilisation obligatoire de **TouchDesigner**
- IA légère compatible avec un traitement en temps réel
- Latence raisonnable
- Matériel audiovisuel accessible et compatible
- **Documentation** complète exigée

## 9. Sécurité et précautions

Même si le projet est expérimental, certaines précautions doivent être prises : 
- Sécuriser les câbles, écrans et équipements physiques
- Éviter les sources de chaleur ou de fumée non contrôlées
- Protéger les données audio/vidéo selon les règles institutionnelles

## 10. Hors-portée du projet

Les éléments suivants ne font pas partie du périmètre du projet : 
- Certification industrielle ou commerciale du portail
- Production en série
- IA lourde nécessitant des serveurs externes complexes

## 11. Critères de réussite

Le projet sera considéré comme réussi si : 
- Le portail permet une **communication bidirectionnelle** fluide et immersive
- L'affichage vidéo est stable est cohérent entre les 2 sites
- L'**IA** fonctionne en temps réel
- L'expérience utilisateur est intuitive, engageante et cohérente
- La **documentation est complète, claire et structurée**
- Le calendrier et les objectifs ont été respectés ou ajustés de manière justifiée

## 12. Livrables attendus

- Un prototype fonctionnel du portail virtuel architectural
- Les fichiers TouchDesigner (`.toe`) pour les 2 sites
- Le code IA (analyse, interaction)
- Documentation complète (démarche, choix techniques, tests)
- Pages wiki regroupant l'ensemble du projet

## 13. Évolution du cahier des charges 

Ce cahier des charges constitue une base de travail initiales. Il pourra être ajusté au fil du projet pour refléter : les contraintes rencontrées, les apprentissages réalisés, les décisions techniques prises, tout en respectant les objectifs principaux.
