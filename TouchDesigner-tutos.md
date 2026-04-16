# Documentation officiel

&rarr; Pour s'assurer d'avoir les prérequis : https://learn.derivative.ca/learning-resources/learning-tips/  
&rarr; Apprendre les fondamentaux de TouchDesigner : https://learn.derivative.ca/courses/100-fundamentals/

## Environnement TouchDesigner

### Familles d'opérateurs 
<img width="479" height="71" alt="image" src="https://github.com/user-attachments/assets/13af5f1b-0b31-4f07-bcc8-2edff5c5fda0" />  

- COMP = Components &rarr; création réseaux modulaires et extensibles
- TOP = Texture Operators &rarr; gestion images/vidéos
- CHOP = Channel Operators &rarr; gestion signaux
- SOP = Surface Operators &rarr; gestion des scènes 3D
- POP = Point Operators (*&rarr; depuis 2025*)
- MAT = Materials
- DAT = Data Operators &rarr; script & python

### Couleurs 
<img width="782" height="529" alt="image" src="https://github.com/user-attachments/assets/ac5978e0-1a8f-470d-a762-50f54b4a0147" />

- Foncé = générateur &rarr; ajoute de nouvelles informations dans le réseau
- Clair = filtres &rarr; n'ajoute aucune nouvelles informations dans le réseau

### Connections
<img width="519" height="254" alt="image" src="https://github.com/user-attachments/assets/16b19de6-46c7-4020-be94-79dcd295810d" />

 - **Fils** *(Wires)*  

&rarr; ne peut être connecté qu'entre des opérateurs de la même famille (couleur)  
&rarr; **animé** = flux de données activement en cours entre les composants  
&rarr; **statique** = aucun flux de données n'est activement en cours entre les composants

<img width="272" height="344" alt="image" src="https://github.com/user-attachments/assets/e028258e-d9ad-413f-8c93-f4594f319628" />

- **Liens** *(Links)*  

&rarr; peut être utilisé pour connecté des opérateurs de même famille ou des familles différentes  
&rarr; apparaissent comme des lignes pointillés
&rarr; **animé** pour indiquer que des flux de données sont activement en cours entre les composants

- **Opérateur : COMPs**  

&rarr; connecteurs supérieurs/inférieurs ou gauche/droite => structure hiérarchique parentales

