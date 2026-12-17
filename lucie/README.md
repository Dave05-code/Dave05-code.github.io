# LUCIE — traduction en espagnol

Traducteur vocal : anglais, français de France et français du Québec vers l'espagnol, et l'inverse.
On écrit, on dicte ou on importe un fichier audio. LUCIE affiche la traduction et la lit avec la
voix de **Vivienne** (voix neuronale Microsoft, la même pour toutes les langues).
L'interface existe en français, en anglais et en espagnol.

- Application : `lucie/index.html`, en ligne sur `https://dave05-code.github.io/lucie/`
  une fois la branche fusionnée dans la branche principale.
- Serveur : `lucie/server/` (Python, FastAPI).

## Les deux modes

| | Sans serveur (mode de secours) | Avec le serveur LUCIE |
|---|---|---|
| Voix | Voix installée dans le navigateur (Vivienne seulement dans Microsoft Edge) | **Vivienne sur tous les appareils** |
| Traduction | MyMemory, standard (pas de nuance France / Québec) | Gemini si une clé est fournie, sinon MyMemory |
| Dictée au micro | Oui (Chrome, Edge, Safari) | Oui |
| Fichier audio | Non | Oui, avec une clé Gemini |
| Télécharger l'audio (MP3) | Non | Oui |

## Mettre le serveur en ligne (gratuit, environ 10 minutes)

1. Créer un compte sur [render.com](https://render.com) avec GitHub.
2. **New › Blueprint**, choisir le dépôt `Dave05-code.github.io`. Render lit `render.yaml` et prépare
   le service `lucie`.
3. Quand Render demande `GEMINI_API_KEY`, coller une clé Gemini gratuite
   ([aistudio.google.com](https://aistudio.google.com), « Get API key »). On peut la laisser vide
   et l'ajouter plus tard dans *Environment*.
4. Attendre la fin du déploiement, puis copier l'adresse du service (par exemple
   `https://lucie-xxxx.onrender.com`).
5. Dans LUCIE, bouton **Réglages** (roue dentée) : coller l'adresse, **Tester**, puis **Enregistrer**.
   Pour l'avoir par défaut sur tous les appareils, la mettre aussi dans `lucie/config.js`.

Le plan gratuit de Render met le serveur en veille après 15 minutes sans visite : la première
traduction suivante peut prendre jusqu'à une minute.

## Réglages du serveur (variables d'environnement)

- `GEMINI_API_KEY` : clé Gemini (traduction France / Québec et transcription des fichiers audio).
- `GEMINI_MODEL` : modèle Gemini, `gemini-2.5-flash` par défaut.
- `ALLOWED_ORIGINS` : sites autorisés à appeler le serveur (`https://dave05-code.github.io`).
- `VOICE` : `fr-FR-VivienneMultilingualNeural` par défaut. `VOICE_RATE` : `-4%` par défaut.
- `MYMEMORY_EMAIL` : facultatif, relève le quota gratuit de MyMemory.

## Lancer en local

```bash
cd lucie/server
pip install -r requirements.txt
uvicorn app:app --port 8000
```

Puis ouvrir `lucie/index.html` avec un petit serveur web (`python -m http.server` dans `lucie/`)
et mettre `http://localhost:8000` dans les Réglages.

## À savoir

La voix de Vivienne passe par la bibliothèque `edge-tts`, qui utilise le service de lecture à voix
haute de Microsoft Edge. Ce service est gratuit mais non officiel : si Microsoft le modifie, il
suffit en général de mettre à jour `edge-tts` (redéployer le serveur). Pour une solution officielle,
le service Azure Speech propose la même voix avec une clé Azure.
