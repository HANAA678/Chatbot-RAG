# Chatbot RAG sur documents internes

Application web de chatbot intelligent capable de répondre aux questions des agents et superviseurs à partir des **documents internes** de l'entreprise, grâce à la technique **RAG (Retrieval-Augmented Generation)**.

> Projet réalisé lors d'un stage d'initiation de un mois chez **Intelcia** (Data Science Lab), du 18/04/2025 au 19/05/2025, dans le cadre du cycle ingénieur Data Science et Informatique à la FST Mohammedia.

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Flask](https://img.shields.io/badge/Flask-Web-black)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-green)
![FAISS](https://img.shields.io/badge/FAISS-Vector%20Search-orange)

---
## ⚠️ IMPORTANT – DONNÉES DE DÉMONSTRATION

**Les fichiers présents dans les dossiers `documents/` et `uploads/` sont fournis uniquement à titre d'exemple.**

- 📁 `documents/` : contient des documents fictifs utilisés pour tester le fonctionnement du chatbot RAG.
- 📁 `uploads/` : contient des fichiers de démonstration utilisés pour illustrer le processus d'importation et de traitement des documents.

**Aucune donnée réelle, personnelle ou confidentielle n'est utilisée.** Ces fichiers sont exclusivement destinés aux tests et à la démonstration du projet.


## Table des matières

1. [Contexte et objectif](#contexte-et-objectif)
2. [Fonctionnalités](#fonctionnalités)
3. [Architecture](#architecture)
4. [Technologies utilisées](#technologies-utilisées)
5. [Structure du projet](#structure-du-projet)
6. [Installation](#installation)
7. [Configuration](#configuration)
8. [Utilisation](#utilisation)
9. [Fonctionnement du pipeline RAG](#fonctionnement-du-pipeline-rag)
10. [Résultats et limites](#résultats-et-limites)
11. [Améliorations possibles](#améliorations-possibles)
12. [Auteure](#auteure)

---

## Contexte et objectif

Les agents et superviseurs doivent souvent chercher des informations dans de nombreux documents internes (procédures, guides, consignes). Cette recherche est longue et source d'erreurs.

L'objectif du projet est de fournir un **assistant conversationnel** qui :

- répond en langage naturel,
- s'appuie uniquement sur les documents internes de l'entreprise,
- limite les réponses inventées (hallucinations) en fournissant au modèle les passages pertinents.

## Fonctionnalités

- Chargement et découpage automatique des documents (PDF).
- Vectorisation des passages et indexation dans une base vectorielle **FAISS**.
- Recherche sémantique des passages les plus pertinents pour chaque question.
- Génération de la réponse avec l'API **OpenAI (GPT-4o)** à partir des passages retrouvés.
- Interface web de discussion (Flask, HTML, CSS, Bootstrap).
- Limitation du nombre de requêtes (Flask-Limiter).
- Stockage des données de l'application avec SQLite / SQLAlchemy.

## Architecture

```
Documents internes (PDF)
        │
        ▼
Chargement + découpage en passages (chunks)      [index_documents.py]
        │
        ▼
Vectorisation (OpenAI Embeddings)
        │
        ▼
Index vectoriel FAISS                            [vectorstore_index/]
        ▲
        │  recherche des passages les plus proches
Question de l'utilisateur ──► Embedding de la question      [app.py]
        │
        ▼
Prompt = question + passages retrouvés
        │
        ▼
OpenAI GPT-4o  ──►  Réponse affichée dans l'interface web (Flask)
```

## Technologies utilisées

| Domaine | Outils |
|---|---|
| Langage | Python |
| Backend web | Flask, Flask-Limiter |
| Base de données | SQLite, SQLAlchemy |
| LLM et embeddings | OpenAI API (GPT-4o, OpenAIEmbeddings) |
| Orchestration RAG | LangChain |
| Recherche vectorielle | FAISS |
| Lecture des PDF | PyMuPDF |
| Frontend | HTML, CSS, Bootstrap 5 |
| Versionnement | Git / GitHub |

## Structure du projet

```
Chatbot-RAG/
├── app.py                 # Application Flask : routes, interface de chat, appel au LLM
├── index_documents.py     # Chargement, découpage, vectorisation et création de l'index FAISS
├── documents/             # Documents sources à indexer
├── vectorstore_index/     # Index FAISS généré
├── uploads/               # Fichiers importés via l'application
├── cache/                 # Fichiers temporaires / cache
├── instance/              # Base de données SQLite de l'application
├── templates/             # Pages HTML (interface web)
├── static/                # CSS, JavaScript, images
└── README.md
```

## Installation

### Prérequis

- Python 3.10 ou supérieur
- Une clé API OpenAI
- Git

### Étapes

```bash
# 1. Cloner le dépôt
git clone https://github.com/HANAA678/Chatbot-RAG.git
cd Chatbot-RAG

# 2. Créer et activer un environnement virtuel
python -m venv venv
source venv/bin/activate        # Windows : venv\Scripts\activate

# 3. Installer les dépendances
pip install -r requirements.txt
```

## Configuration

Créez un fichier `.env` à la racine du projet (ne le publiez jamais sur GitHub) :

```env
OPENAI_API_KEY=votre_cle_api
SECRET_KEY=une_cle_secrete_flask
```

## Utilisation

### 1. Indexer les documents

Placez vos documents dans le dossier `documents/`, puis lancez l'indexation :

```bash
python index_documents.py
```

L'index FAISS est créé dans `vectorstore_index/`.

### 2. Lancer l'application

```bash
python app.py
```

Ouvrez ensuite `http://localhost:5000` dans votre navigateur et posez vos questions.

## Fonctionnement du pipeline RAG

1. **Chargement et découpage** : les documents sont lus (PyMuPDF) puis découpés en passages de taille limitée, avec un léger chevauchement pour ne pas couper le sens.
2. **Vectorisation et indexation** : chaque passage est transformé en vecteur (OpenAIEmbeddings) puis stocké dans un index **FAISS**.
3. **Recherche** : la question est vectorisée, et FAISS retourne les passages les plus proches sémantiquement.
4. **Génération** : les passages retrouvés sont injectés dans le prompt envoyé à **GPT-4o**, qui rédige une réponse fondée sur ces extraits.
5. **Affichage** : la réponse est renvoyée à l'interface web Flask.

## Résultats et limites

- Le chatbot répond à partir des documents internes fournis, sans réentraîner de modèle.
- La qualité des réponses dépend de la qualité du découpage et de la pertinence des passages retrouvés.
- Le modèle ne peut pas répondre si l'information est absente des documents.

<!-- Ajoutez ici vos résultats réels : nombre de documents indexés, temps de réponse moyen, captures d'écran, exemples de questions et réponses. -->

## Améliorations possibles

- Afficher les **sources** (document et page) sous chaque réponse.
- Gérer l'historique de conversation pour les questions de suivi.
- Évaluer la qualité des réponses (jeu de questions de test, métriques RAG).
- Tester d'autres stratégies de découpage et un reranking des passages.
- Supporter d'autres formats (Word, HTML) et la mise à jour automatique de l'index.
- Ajouter l'authentification des utilisateurs et un déploiement avec Docker.

## Auteure

**Hanaa Kachoub**, élève ingénieure en Data Science et Informatique, FST Mohammedia

- LinkedIn : [linkedin.com/in/hanaa-kachoub-51758a248](https://linkedin.com/in/hanaa-kachoub-51758a248)
- GitHub : [github.com/HANAA678](https://github.com/HANAA678)
- Email : hanaa.kachoub@gmail.com
