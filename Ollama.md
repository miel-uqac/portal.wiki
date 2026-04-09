# Ollama

Ollama est un outil permettant `d'exécuter des modèles de langage (LLM) directement en local sur votre machine`, sans dépendre d'un service cloud. Il simplifie le téléchargement, la gestion et l'utilisation de modèles comme Llama ou Mistral.

Il est également possible `d'utiliser des modèles hébergés dans le cloud` en complément ou en alternative au local. Cette approche permet d'accéder à des modèles plus puissants.

## Installation

Il existe différentes manières d'installer Ollama : 

### Powershell (Windows)

Exécutez la commande suivante dans un terminal PowerShell : 

`irm https://ollama.com/install.ps1 | iex`

### Site officiel

Vous pouvez également télécharger l'installeur directement depuis [la page officielle](https://ollama.com/download).

## Fonctionnement

Pour une prise en main rapide, consultez [la documentation officielle](https://docs.ollama.com/quickstart)  

### Lancer Ollama

Pour démarer Ollama, utilisez simplement la commande : `ollama`.  
Un menu interactif s'affichera dans le terminal.

### Exécuter un modèle

Pour lancer un modèle spécifique : `ollama run <nom_modele>`  

### Installer un modèle`

Pour installer un modèle spécifique : `ollama pull <nom_modele>`  

### Faire tourner Ollama sur un ordinateur externe

Par défaut, Ollama n'écoute les requêtes seulement que si elles sont locales (qu'elles proviennent du même ordinateur).  
Donc, si on souhaite faire tourner les modèles sur un autre ordinateur, il faut qu'on indique à Ollama qu'il doit écouter les requêtes des autres ordinateurs avec la commande suivante (dans un terminal Powershell) : `$env:OLLAMA_HOST="<ip_ordinateur>"; ollama serve`

### Vérifier que le service fonctionne

Ouvrez votre navigateur et entrez l'adresse suivante : `http://localhost:11434`  
Si Ollama fonctionne correctement, le message suivant s'affichera : `Ollama is running`

### Utilisation de l'API
Ollama met en place une API accessible à l'adresse suivante : `http://localhost:11434/api/generate`  
Cette API permet d'envoyer des requêtes pour générer du texte à partir des modèles installés.