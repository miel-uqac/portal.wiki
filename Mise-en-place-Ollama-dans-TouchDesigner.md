# Objectif

Intégrer Ollama dans le pipeline TouchDesigner pour faire appel à des modèles d'IA génératives.  
Pour savoir comment installer Ollama : [[Wiki | Ollama]]

<img width="550" height="508" alt="{43CAA862-FEB3-42D5-B9B7-D69B1BD77EB0}" src="https://github.com/user-attachments/assets/06ec3804-c0ad-49ca-b009-c8b63ab29200" />

# Architecture du Pipeline

<img width="1125" height="634" alt="image" src="https://github.com/user-attachments/assets/aea98787-b8de-44f3-9ad3-2f8f2401fd3b" />

Le flux de données suit ce cheminement : 
1. **Entrée (Input)** : On récupère le texte entrer par l'utilisateur.
2. **Déclenchement** : Un ``DAT Execute`` surveille les changements du texte et déclenche une requête lorsque le texte est modifié.
3. **Requête API** : Le ``Web Client DAT`` envoie une requête POST au serveur Ollama via le réseau local (ou Tailscale).
4. **Réception** : Le script de callback extrait le texte de la réponse JSON d'Ollama.
5. **Sortie (Output)** : Le texte final est envoyé vers les composants gérant l'interface.

# Configuration du Web Client DAT

Pour communiquer avec Ollama, le ``Web Client DAT`` doit être configuré ainsi : 
- **URL** &rarr; On doit renseigner l'url suivante avec l'ip de l'ordinateur sur lequel tourne le serveur Ollama :
```
http://<ip_ordinateur_ollama>:11434/api/generate
```
- **Request Method** : POST

# Logique Python

Le coeur de l'intégration repose sur deux scripts : 
- **Le déclencheur** (``DAT Execute``) :   
Ce script s'exécute à chaque modification du texte. Il prépare le "prompt", indique le modèle à utiliser pour Ollama et l'envoie.
```py
def onTableChange(dat: DAT, prevDAT: DAT, info: ChangedDATInfo):
	"""
	Called when a table change occurs. This callback can be used to evaluate 
	several change conditions simultaneously.

	Args:
		dat: The changed DAT
		prevDAT: The DAT containing previous contents
		info: ChangedDATInfo object with specific details on what changed
	"""
	import json

	op('text_IA').text = "Chargement de la réponse ..."

	#on récupère le texte
	user_text = dat.text.strip()

	#Si le texte n'est pas vide, on lance l'IA
	if len(user_text) > 0:
		url = "http://<ip_ordi_ollama>/api/generate"

		payload = {
			"model" : "<nom_modele>",
			"prompt" : f"Reformule mon message avec un ton énervé : '{user_text}'. Je veux que si la phrase fais plus de 5 mots que tu ajoutes le caractère de saut de ligne tous les 5 mots pour l'affichage. Donne moi uniquement le texte sans commentaire ni emoji ni guillemet. Je ne veux pas que tu me répondes, je veux que tu reformules mon texte.,
			"stream" : False #envoi tout et non pas petit à petit
		}

		#On envoie la requête au Webclient
		op('webclient1').request(url, 'POST', data=json.dumps(payload))
	return

```
- **Le traitement de la réponse** (``Web Client DAT``) :   
Ollama renvoie des données au format JSON. Le callback ``onResponse`` utilise la bibliothèque ``json`` de Python pour isoler uniquement le champ ``response`` qui correspond uniquement à l'IA.
```python
def onResponse(dat: webclientDAT, statusCode: Dict[str, Any], 
			   headerDict: Dict[str, str], data: bytes, id: int):
	"""
	Called when a response is received.
	
	Args:
		dat: The connected Web Client DAT
		statusCode: Status code dictionary with 'code' and 'message'
		headerDict: The header of the response from the server formatted as a 
			dictionary. Only sent once when streaming.
		data: Response data
		id: The request's unique identifier
	"""
	op('text_IA').text = "Hello world !"
	if statusCode['code'] == 200:
		op('text_IA').text = json.loads(data)['response']
	else:
		op('text_IA').text = f"Erreur API : {statusCode['code']} - {statusCode['message']}"
	return
```

