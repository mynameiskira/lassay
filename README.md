# LASSAY

**L'assistant IA souverain de l'Assemblée nationale**

<p align="center">
  <img src="logo.png" alt="LASSAY Logo" width="300">
</p>

---

## Le constat

85 % des députés et collaborateurs utilisent déjà l'IA au quotidien, souvent via des outils externes non maîtrisés. Données sensibles exposées, aucune traçabilité, aucun contrôle : l'Assemblée nationale a besoin d'une alternative souveraine.

## La solution

**LASSAY** est une plateforme web interne unique qui centralise tous les usages IA du quotidien parlementaire, hébergée intégralement dans le périmètre de l'Assemblée nationale.

### Trois piliers

| Pilier | Description |
|---|---|
| **Recherche documentaire** | Q&A sourcé sur les textes de loi, rapports parlementaires et données ouvertes de l'AN. Chaque réponse cite ses sources. |
| **Récap automatique de réunions** | Transcription, extraction des décisions clés et synthèse structurée des réunions et auditions. |
| **IA ambiante** | Point d'accès IA unique dans tous les locaux de l'Assemblée, accessible à l'ensemble des collaborateurs. |

### Principe fondateur : souveraineté totale

- **Modèles auto-hébergés** via [Ollama](https://ollama.com/) — aucune donnée ne sort du périmètre de l'AN
- **Traçabilité complète** — chaque réponse est auditable et sourcée
- **Aucune dépendance externe** — infrastructure maîtrisée de bout en bout

## Pourquoi c'est structurant

LASSAY n'est pas un outil de plus. C'est **l'infrastructure commune** qui fédère les futures initiatives IA de l'Assemblée dans un écosystème sécurisé unique, plutôt qu'en silos externes.

## MVP

- Chat Q&A sourcé sur un corpus réel de l'Assemblée nationale
- Pipeline RAG (Retrieval-Augmented Generation) local
- Interface web simple et accessible
- Modèles LLM auto-hébergés via Ollama

## Architecture technique

```
┌─────────────────────────────────────────┐
│           Interface Web (Frontend)       │
├─────────────────────────────────────────┤
│            API Backend (Python)          │
├──────────┬──────────┬───────────────────┤
│  RAG     │ Récap    │  IA ambiante      │
│  Engine  │ Réunions │  (API interne)    │
├──────────┴──────────┴───────────────────┤
│         Ollama (LLM auto-hébergé)       │
├─────────────────────────────────────────┤
│      Base vectorielle (embeddings)      │
└─────────────────────────────────────────┘
```

## Équipe

Projet développé dans le cadre du **Hackathon 2026 de l'Assemblée nationale**.

## Licence

Ce projet est distribué sous licence MIT. Voir le fichier [LICENSE](LICENSE) pour plus de détails.
