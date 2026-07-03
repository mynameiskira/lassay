# Majid | Backend API

## Rôle
Serveur API, WebSocket, orchestration LLM, point central de l'architecture

## Stack
- Python 3.11+
- FastAPI + Uvicorn
- WebSocket natif FastAPI
- httpx (client async vers Ollama)
- python-dotenv

## Tâches

### Matin

1. Init projet backend dans `/backend` avec FastAPI
2. Endpoint `GET /api/health` : status serveur + status Ollama
3. WebSocket `/ws/chat` : réception message JSON, appel Ollama en streaming, renvoi token par token
4. Client Ollama async : appel `POST http://localhost:11434/api/generate` avec stream=true
5. Gestion du contexte de conversation (historique en mémoire par session WebSocket)
6. Fallback : si Ollama est down, basculer sur une API web (Groq gratuit ou autre) pour la démo

### Après-midi

7. Endpoint `POST /api/chat` (REST classique, fallback si WebSocket pose problème)
8. Intégration du module RAG de Bilal : avant d'appeler le LLM, récupérer les documents pertinents et les injecter dans le prompt
9. Prompt système LASSAY : personnalité, consignes de réponse sourcée, ton institutionnel
10. CORS configuré pour le frontend
11. Logging structuré de chaque requête/réponse (traçabilité)
12. Script de lancement unique `start.sh` qui démarre Ollama + backend + frontend

### Livrables
- API FastAPI fonctionnelle avec WebSocket streaming
- Connexion Ollama avec fallback web
- Intégration RAG (consommation du module de Bilal)
- Script de démarrage global

### Endpoints exposés
| Méthode | URL | Description |
|---------|-----|-------------|
| GET | `/api/health` | Status serveur et Ollama |
| WebSocket | `/ws/chat` | Chat streaming temps réel |
| POST | `/api/chat` | Chat REST (fallback) |

### Arborescence cible
```
backend/
├── app/
│   ├── main.py
│   ├── routes/
│   │   ├── chat.py
│   │   └── health.py
│   ├── services/
│   │   ├── ollama_client.py
│   │   ├── rag_service.py
│   │   └── fallback_client.py
│   ├── prompts/
│   │   └── system.py
│   └── config.py
├── start.sh
├── requirements.txt
└── .env.example
```

### Format WebSocket
```json
// Client vers Serveur
{"type": "message", "content": "Quel est le rôle du rapporteur ?"}

// Serveur vers Client (stream)
{"type": "token", "content": "Le"}
{"type": "token", "content": " rapporteur"}
{"type": "done", "sources": ["Article 43 Constitution"]}
```
