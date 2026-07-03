# Bilal | RAG, Data, Infra

## Rôle
Pipeline RAG (ingestion de documents, vectorisation, recherche sémantique), corpus AN, déploiement

## Stack
- Python 3.11+
- ChromaDB (base vectorielle, zéro config)
- Sentence-Transformers (`all-MiniLM-L6-v2` ou modèle français)
- BeautifulSoup / requests (scraping données AN)
- Docker + Docker Compose
- Ollama

## Tâches

### Matin

1. Installer Ollama, pull le modèle `mistral` (ou `llama3`) et vérifier qu'il tourne
2. Init ChromaDB dans `/backend/data/`
3. Script d'ingestion `ingest.py` : lire des fichiers texte/PDF, les découper en chunks, les vectoriser, les stocker dans ChromaDB
4. Récupérer un corpus initial : textes de loi clés, règlement de l'AN, quelques rapports (données ouvertes data.assemblee-nationale.fr)
5. Module `rag_service.py` : fonction `retrieve(query) -> list[Document]` qui retourne les 3 à 5 chunks les plus pertinents

### Après-midi

6. Enrichir le corpus : scraper les comptes rendus récents, les fiches de synthèse
7. Optimiser le chunking (taille des morceaux, overlap) pour des réponses précises
8. Ajouter les métadonnées aux chunks (titre du document, date, URL source) pour le sourcing
9. Docker Compose : un fichier `docker-compose.yml` à la racine qui lance tout (Ollama, backend, frontend)
10. Tester le RAG de bout en bout avec Majid : question > recherche vectorielle > prompt enrichi > réponse sourcée
11. Script de reset : vider et recréer la base vectorielle proprement

### Livrables
- ChromaDB peuplée avec un vrai corpus AN
- Module RAG utilisable par le backend
- Docker Compose fonctionnel
- Scripts d'ingestion reproductibles

### Module RAG exposé
```python
# rag_service.py
async def retrieve(query: str, top_k: int = 5) -> list[dict]:
    """
    Retourne les documents les plus pertinents.
    Chaque dict contient : content, source, title, score
    """
```

### Arborescence cible
```
backend/
├── app/services/
│   └── rag_service.py
├── data/
│   ├── chroma/           # base vectorielle
│   └── corpus/           # fichiers sources bruts
├── scripts/
│   ├── ingest.py
│   └── reset_db.py
docker-compose.yml
```

### Sources de données
| Source | URL | Format |
|--------|-----|--------|
| Données ouvertes AN | data.assemblee-nationale.fr | JSON/XML |
| Textes de loi | legifrance.gouv.fr | HTML |
| Règlement AN | assemblee-nationale.fr/dyn/le-reglement | HTML |
| Comptes rendus | assemblee-nationale.fr/dyn/comptes-rendus | HTML |
