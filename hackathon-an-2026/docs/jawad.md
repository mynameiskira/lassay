# Jawad | Voice Pipeline

## Rôle
Pipeline vocal complet : transcription audio vers texte (STT), synthèse vocale (TTS), gestion du flux audio

## Stack
- Python 3.11+
- Faster-Whisper (STT local, léger et rapide)
- Edge-TTS (synthèse vocale Microsoft, gratuit, qualité native)
- FastAPI (endpoints audio intégrés au backend de Majid)
- ffmpeg

## Tâches

### Matin

1. Installer et configurer Faster-Whisper avec le modèle `base` ou `small` (français)
2. Endpoint `POST /api/voice/transcribe` : reçoit un fichier audio (webm/wav), retourne le texte transcrit
3. Endpoint `POST /api/voice/synthesize` : reçoit du texte, retourne un fichier audio mp3 via Edge-TTS
4. Tester le pipeline complet : audio in > texte > LLM > texte > audio out
5. Optimiser la latence : transcription en moins de 2 secondes sur du matériel standard

### Après-midi

6. Endpoint `POST /api/voice/chat` : pipeline complet en un appel (audio in, réponse audio out)
7. Choix de la voix française Edge-TTS (voix naturelle, ex: `fr-FR-DeniseNeural`)
8. Coordination avec Ariane : le frontend envoie l'audio brut via fetch, récupère l'audio réponse
9. Fallback navigateur : si le serveur vocal est lent, utiliser Web Speech API côté client (Ariane gère)
10. Tests de bout en bout avec différents accents et débits de parole

### Livrables
- Module vocal intégré au backend
- STT Whisper fonctionnel en français
- TTS Edge-TTS avec voix française naturelle
- Pipeline vocal complet testable

### Endpoints exposés
| Méthode | URL | Description |
|---------|-----|-------------|
| POST | `/api/voice/transcribe` | Audio vers texte (STT) |
| POST | `/api/voice/synthesize` | Texte vers audio (TTS) |
| POST | `/api/voice/chat` | Pipeline complet vocal |

### Arborescence cible
```
backend/app/
├── routes/
│   └── voice.py
├── services/
│   ├── stt_service.py
│   └── tts_service.py
```

### Format échanges
```
# Transcription
POST /api/voice/transcribe
Content-Type: multipart/form-data
Body: file=audio.webm
Response: {"text": "Quel est le rôle du rapporteur ?"}

# Synthèse
POST /api/voice/synthesize
Body: {"text": "Le rapporteur est chargé de..."}
Response: audio/mpeg (fichier mp3)

# Chat vocal complet
POST /api/voice/chat
Content-Type: multipart/form-data
Body: file=audio.webm
Response: audio/mpeg (réponse vocale)
```
