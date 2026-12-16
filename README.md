# LabMentor-AI

Assistant pédagogique basé sur la génération augmentée par récupération (RAG), conçu pour le cours INF1900 (Projet de systèmes embarqués) de Polytechnique Montréal.

![Python](https://img.shields.io/badge/python-3.12-blue)
![Streamlit](https://img.shields.io/badge/interface-Streamlit-red)
![ChromaDB](https://img.shields.io/badge/vector%20store-ChromaDB-orange)
![Gemini](https://img.shields.io/badge/LLM-Google%20Gemini-4285F4)
![Docker](https://img.shields.io/badge/deploy-Docker-2496ED)


## Présentation

Dans un cours de systèmes embarqués, les étudiants doivent consulter une documentation abondante et dispersée : site du cours, énoncés de travaux pratiques, fiche technique du microcontrôleur ATmega324PA. LabMentor-AI facilite cet accès en répondant aux questions à partir de la documentation officielle du cours.

L'assistant adopte le rôle d'un chargé de laboratoire : il explique les concepts, indique les registres et ressources pertinents, et cite ses sources, sans fournir de solution complète aux travaux pratiques.

**Caractéristiques principales**

- Réponses fondées sur le contenu du cours grâce à une recherche sémantique
- Approche pédagogique : guidage et exemples ciblés plutôt que code complet
- Affichage des passages sources pour chaque réponse, afin de permettre la vérification
- Support du français et de l'anglais
- Déploiement reproductible avec Docker

## Architecture

Le système repose sur une architecture RAG : une recherche sémantique dans un corpus alimente un modèle de langage, ce qui ancre les réponses dans des documents précis et limite les réponses non fondées. Il comprend deux phases indépendantes.

**1. Ingestion (hors ligne)**

1. Exploration récursive du site du cours (profondeur maximale de 3) à partir de l'URL d'entrée
2. Extraction du texte avec BeautifulSoup
3. Découpage en segments de 2000 caractères avec un chevauchement de 200
4. Calcul des embeddings (`gemini-embedding-001`) et stockage dans ChromaDB

**2. Interrogation (en ligne)**

1. Réception de la question via l'interface Streamlit
2. Recherche des 5 segments les plus proches dans la base vectorielle
3. Construction d'un prompt contenant le contexte récupéré et les consignes pédagogiques
4. Génération de la réponse avec Gemini et affichage des sources

```
Site du cours ──► Scraper ──► Découpage ──► Embeddings ──► ChromaDB
                                                              │
Question ──► Streamlit ──► Recherche (top 5) ◄────────────────┘
                               │
                               ▼
                         Prompt + contexte ──► Gemini ──► Réponse + sources
```

## Technologies

| Composant | Technologie |
|---|---|
| Langage | Python 3.12 |
| Interface | Streamlit |
| Orchestration | LangChain |
| Modèle de langage et embeddings | Google Gemini |
| Base vectorielle | ChromaDB |
| Collecte web | BeautifulSoup |
| Conteneurisation | Docker, Docker Compose |

## Structure du projet

```
LabMentor-AI/
├── src/
│   ├── app.py            Interface Streamlit
│   ├── rag_engine.py     Prompt et chaîne de génération
│   ├── database.py       Création et chargement de la base vectorielle
│   ├── scraper.py        Exploration du site du cours
│   ├── ingest.py         Point d'entrée de l'ingestion
│   └── config.py         Paramètres (modèles, URL, chemins)
├── test/
│   └── tester.py         Vérification de la clé API
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── .env.example
```

## Installation

### Prérequis

- Une clé API Google Gemini ([Google AI Studio](https://aistudio.google.com/apikey))
- Docker et Docker Compose, **ou** Python 3.12 ou supérieur

### Récupération du dépôt

```bash
git clone https://github.com/Khoyazone/LabMentor-AI.git
cd LabMentor-AI
```

### Configuration de la clé API

```bash
cp .env.example .env
```

Renseigner la clé dans le fichier `.env` :

```
GOOGLE_API_KEY=votre-clé-api
```

Le fichier `.env` est exclu du suivi Git et ne doit pas être partagé.

## Utilisation

### Avec Docker (recommandé)

Construction de la base de connaissances (à effectuer une première fois, puis lors des mises à jour du contenu) :

```bash
docker compose run --rm ingest
```

Démarrage de l'application :

```bash
docker compose up app
```

L'interface est accessible à l'adresse `http://localhost:8501`. La base vectorielle est conservée dans le volume Docker `chroma_data` et persiste entre les redémarrages.

| Opération | Commande |
|---|---|
| Reconstruire l'image après modification du code | `docker compose build` |
| Démarrer en arrière-plan | `docker compose up -d app` |
| Consulter les journaux | `docker compose logs -f app` |
| Arrêter l'application | `docker compose down` |
| Supprimer la base vectorielle | `docker compose down -v` |

### Sans Docker

```bash
python3 -m venv env
source env/bin/activate          # Windows : env\Scripts\activate
pip install -r requirements.txt

python3 src/ingest.py            # construction de la base
streamlit run src/app.py
```

## Configuration

Les paramètres sont définis dans [`src/config.py`](src/config.py).

| Paramètre | Valeur par défaut | Description |
|---|---|---|
| `ENTRY_URL` | `https://cours.polymtl.ca/inf1900/` | URL de départ de l'exploration |
| `DB_PATH` | `./inf1900_db` | Emplacement de la base vectorielle |
| `EMBEDDING_MODEL` | `gemini-embedding-001` | Modèle d'embeddings |
| `LLM_MODEL` | `gemini-flash-latest` | Modèle de génération |

Variable d'environnement requise : `GOOGLE_API_KEY`.

## Limites connues

- **Documents PDF** : seules les pages HTML sont indexées. Les énoncés et fiches techniques au format PDF ne sont pas pris en compte.
- **Réingestion** : chaque ingestion ajoute des segments à la base existante sans supprimer les précédents, ce qui peut produire des doublons. Supprimer la base avant de réingérer.
- **Absence de mémoire conversationnelle** : chaque question est traitée indépendamment des précédentes.
- **Fiabilité** : comme tout système génératif, l'assistant peut produire des réponses inexactes. Elles doivent être validées avec la documentation officielle du cours.

## Évolutions prévues

- Indexation des PDF (énoncés de TP, fiche technique de l'ATmega324PA) avec numéro de page
- Déduplication des segments lors de la réingestion
- Gestion de l'historique de conversation
- Jeu de questions de référence pour évaluer quantitativement la qualité de la recherche
- Réponses en streaming

## Dépannage

**Message « La base de données n'est pas chargée »**
La base vectorielle n'a pas encore été créée. Exécuter l'ingestion (`docker compose run --rm ingest` ou `python3 src/ingest.py`).

**Erreur `GOOGLE_API_KEY not found`**
Vérifier la présence du fichier `.env` à la racine du projet et la validité de la clé. La commande `python3 test/tester.py` permet de tester la clé indépendamment de l'application.

**Résultats redondants après plusieurs ingestions**
Supprimer la base (`docker compose down -v`, ou effacer le dossier `inf1900_db/`) avant de relancer l'ingestion.

## Avertissement

Ce projet est indépendant et n'est pas affilié à Polytechnique Montréal. Les réponses générées sont fournies à titre d'aide et doivent être validées avec la documentation officielle du cours.
