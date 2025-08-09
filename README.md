# Suivi de parc

Ce dépôt contient un exemple minimal d'architecture pour un tableau de bord composé d'une API FastAPI et d'une interface React (Vite + TypeScript).

## Architecture

```
backend/   API FastAPI exposant un endpoint `/health`
frontend/  Application React interrogeant l'API
docs/      Documentation additionnelle
```

## Prérequis

- Python 3.10+
- Node.js 18+

## Démarrage rapide

### Backend
```bash
cd backend
pip install -r requirements.txt
uvicorn backend.main:app --reload
```
La route `GET /health` doit retourner `{ "status": "ok" }`.

Tests :
```bash
pytest
```

### Frontend
```bash
cd frontend
npm install
npm run dev
```
Le composant principal affiche l'état de santé de l'API.

Tests :
```bash
npm test
```

## Notes de développement
- Adaptez cette base pour ajouter l'authentification, la gestion d'état et les composants de visualisation.
- Les dossiers `backend/tests` et `frontend/src` contiennent des exemples de tests unitaires.

## Licence
Projet fourni à titre d'exemple sans licence spécifique.
