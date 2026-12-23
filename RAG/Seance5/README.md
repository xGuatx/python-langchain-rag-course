# Séance 5 - Projet RAG Complet

Assistant qui répond à des questions à partir d'un corpus de documents :
LangChain + PostgreSQL/pgvector pour la recherche, Codestral (Mistral) pour la réponse.

## Installation

Prérequis : Python 3.11 ou plus récent, PostgreSQL avec l'extension pgvector.

```bash
# PostgreSQL + pgvector (exemple avec Docker, accessible seulement depuis cette machine)
docker run -d --name rag-db -p 127.0.0.1:5432:5432 \
  -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=rag_database pgvector/pgvector:pg16

pip install -r requirements.txt     # ou ./install.sh
cp .env.example .env                # puis y mettre CODESTRAL_API_KEY
```

## Corpus

- fichiers `.txt` : dans `Corpus/`
- fichiers `.md` : dans `Corpus/Corpus documentaire/` (dossier ignoré par git)

Le corpus est indexé au premier lancement, puis réutilisé. Pour réindexer après
l'avoir modifié, vider la base (par exemple recréer le conteneur ci-dessus).

## Utilisation

```bash
python cli_interface.py          # interface en ligne de commande (!help pour l'aide)
python rag_web/src/main.py       # interface web : http://localhost:5000
python validation_finale.py      # pose 10 questions et affiche un bilan
python create_seance5_final.py   # crée Seance5.pdf et une archive ZIP
```

Les conversations sont enregistrées dans `sessions/`.
