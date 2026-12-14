# Prise en main de taskBoard

## Lancer les tests
pytest -v

## Limite du stockage
Les tâches sont gardées en mémoire (app/store.py).
Elles disparaissent à chaque redémarrage du serveur.

## L'environnement .venv
.venv est un environnement virtuel Python : il garde les dépendances du projet (FastAPI, uvicorn, pytest…) à part du reste de l'ordinateur. Il ne se versionne pas. On l'active dans chaque nouveau terminal : .venv\Scripts\Activate.ps1

## Lancer taskBoard
uvicorn app.main:app --reload --port 8000
Puis ouvrir http://127.0.0.1:8000/docs
