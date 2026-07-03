# Ariane | Frontend

## Rôle
Interface web (chat texte + vocal), design, UX

## Stack
- Vite + React + TypeScript
- Tailwind CSS
- WebSocket (connexion temps réel avec le backend)
- Web Speech API (micro navigateur)

## Tâches

### Matin

1. Init projet frontend dans `/frontend` avec Vite + React + TS + Tailwind
2. Layout principal : sidebar navigation + zone de chat pleine page
3. Composant `ChatMessage` : bulles utilisateur / assistant, rendu markdown, sources cliquables
4. Composant `ChatInput` : champ texte, envoi avec Entrée, bouton micro
5. Connexion WebSocket au backend (`ws://localhost:8000/ws/chat`)
6. Affichage du streaming token par token (réponse progressive)

### Après-midi

7. Bouton micro : activation Web Speech API, transcription live dans le champ texte, envoi auto
8. Lecture vocale des réponses via `SpeechSynthesis` navigateur (bouton play sur chaque message)
9. Écran d'accueil avec logo LASSAY, suggestions de questions
10. Responsive mobile, animations fluides (transitions Tailwind)
11. Indicateur "en train de répondre" (skeleton / dots)
12. Mode sombre par défaut, palette bleu marine / blanc / or

### Livrables
- App React buildée, connectée au backend via WebSocket
- Interface utilisable en texte ET en vocal depuis le navigateur
- Design propre, sobre, institutionnel

### Endpoints à consommer
| Méthode | URL | Usage |
|---------|-----|-------|
| WebSocket | `ws://localhost:8000/ws/chat` | Chat temps réel (envoi question, réception stream) |
| GET | `/api/health` | Status du serveur |

### Arborescence cible
```
frontend/
├── src/
│   ├── components/
│   │   ├── ChatMessage.tsx
│   │   ├── ChatInput.tsx
│   │   ├── VoiceButton.tsx
│   │   ├── Sidebar.tsx
│   │   └── WelcomeScreen.tsx
│   ├── hooks/
│   │   ├── useWebSocket.ts
│   │   └── useVoice.ts
│   ├── App.tsx
│   └── main.tsx
├── tailwind.config.ts
└── package.json
```
