# LASSAY — L'assistant IA souverain de l'Assemblée nationale

## Résumé

Une plateforme interne qui centralise la recherche documentaire (Q&A sur les textes de loi, rapports et données parlementaires), le récap automatique de réunions et l'accès IA dans les locaux, le tout hébergé en interne avec des modèles auto-hébergés (Ollama) pour garantir une souveraineté totale des données.

## Le problème

85 % des députés et collaborateurs utilisent déjà l'IA, souvent via des outils externes non maîtrisés, exposant des données sensibles sans traçabilité. L'Assemblée nationale a besoin d'une alternative souveraine, sécurisée et centralisée.

## La solution

![Logo LASSAY](images/logo.png)

**LASSAY** est une plateforme web interne unique, centralisant tous les usages IA du quotidien parlementaire.

### Trois piliers

- **Recherche documentaire** — Q&A sourcé sur les textes de loi, rapports parlementaires et données ouvertes de l'AN. Chaque réponse cite ses sources.
- **Récap automatique de réunions** — Transcription, extraction des décisions clés et synthèse structurée des réunions et auditions.
- **IA ambiante** — Point d'accès IA unique dans tous les locaux de l'Assemblée, accessible à l'ensemble des collaborateurs.

### Souveraineté totale

- Modèles auto-hébergés via Ollama — aucune donnée ne sort du périmètre de l'AN
- Traçabilité complète — chaque réponse est auditable et sourcée
- Aucune dépendance externe — infrastructure maîtrisée de bout en bout

## Pourquoi c'est structurant

LASSAY n'est pas un outil de plus. C'est l'infrastructure commune qui fédère les futures initiatives IA de l'Assemblée dans un écosystème sécurisé unique, plutôt qu'en silos externes.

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

## MVP

- Chat Q&A sourcé sur un corpus réel de l'Assemblée nationale
- Pipeline RAG (Retrieval-Augmented Generation) local
- Interface web simple et accessible
- Modèles LLM auto-hébergés via Ollama

## Équipe

Projet développé dans le cadre du Hackathon 2026 de l'Assemblée nationale.
