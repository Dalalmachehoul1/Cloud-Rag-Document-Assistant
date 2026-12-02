# Cloud RAG Document Assistant

**Assistant intelligent de recherche documentaire et de questions-réponses basé sur le Cloud et l'architecture RAG**

## Présentation du projet

Cloud RAG Document Assistant est une application intelligente de recherche documentaire et de questions-réponses reposant sur l'architecture **Retrieval-Augmented Generation (RAG)** et les technologies du Cloud Computing.

L'application permet aux utilisateurs de téléverser des documents PDF et d'interagir avec leur contenu en langage naturel. Au lieu de rechercher manuellement des informations dans des documents volumineux, les utilisateurs peuvent poser directement leurs questions et obtenir des réponses contextualisées à partir des informations contenues dans leurs documents.

La solution combine le stockage Cloud, le traitement automatisé des documents, la recherche sémantique, les bases de données vectorielles et les grands modèles de langage (LLM) afin de fournir un assistant documentaire intelligent et performant.

## Objectifs du projet

Les principaux objectifs de ce projet sont :

- Développer une application intelligente de recherche documentaire et de questions-réponses.
- Automatiser l'importation et l'extraction du contenu des documents PDF.
- Mettre en place une recherche sémantique basée sur les représentations vectorielles (embeddings).
- Concevoir un pipeline RAG permettant de générer des réponses contextualisées.
- Intégrer un grand modèle de langage exécuté localement.
- Exploiter les services AWS pour le stockage Cloud et le traitement Serverless.
- Développer une interface web simple et intuitive.
- Conteneuriser l'application à l'aide de Docker.

## Architecture du système

L'application repose sur une architecture modulaire composée des éléments suivants :

1. **Importation des documents :** les utilisateurs téléversent leurs fichiers PDF via l'interface Streamlit.
2. **Stockage Cloud :** Amazon S3 assure le stockage des documents importés.
3. **Traitement des documents :** AWS Lambda et Python permettent d'automatiser l'extraction, le nettoyage et le découpage du texte.
4. **Génération des embeddings :** Sentence Transformers transforme les segments de texte en représentations vectorielles.
5. **Stockage vectoriel :** ChromaDB stocke les embeddings ainsi que les métadonnées associées aux documents.
6. **Recherche sémantique :** le système retrouve les segments de documents les plus pertinents par rapport à la question de l'utilisateur.
7. **Génération des réponses :** Ollama exécute localement un modèle de langage (LLM) afin de générer des réponses contextualisées à partir des informations récupérées.
8. **API Backend :** FastAPI assure la communication entre les différents composants de l'application.
9. **Interface utilisateur :** Streamlit fournit une interface permettant de gérer les documents et d'interagir avec l'assistant intelligent.

## Technologies utilisées

| Catégorie | Technologies |
|---|---|
| Langage de programmation | Python |
| Stockage Cloud | AWS S3 |
| Calcul Serverless | AWS Lambda |
| Backend | FastAPI |
| Interface utilisateur | Streamlit |
| Traitement documentaire | PyMuPDF / Python |
| Génération des embeddings | Sentence Transformers |
| Base de données vectorielle | ChromaDB |
| Modèle de langage (LLM) | Ollama |
| Architecture IA | Retrieval-Augmented Generation (RAG) |
| Conteneurisation | Docker |
| Gestion de versions | Git & GitHub |

## Structure du projet

```text
cloud-rag-document-assistant/
│
├── app/
│   ├── frontend/
│   │   └── streamlit_app.py
│   │
│   └── backend/
│       ├── main.py
│       └── routes/
│
├── src/
│   ├── ingestion/
│   │   ├── pdf_loader.py
│   │   └── text_splitter.py
│   │
│   ├── embeddings/
│   │   └── embedding_model.py
│   │
│   ├── vectorstore/
│   │   └── chroma_store.py
│   │
│   ├── rag/
│   │   ├── retriever.py
│   │   └── generator.py
│   │
│   └── cloud/
│       ├── s3_service.py
│       └── lambda_handler.py
│
├── tests/
│
├── data/
│   └── .gitkeep
│
├── docs/
│   └── architecture.md
│
├── .env.example
├── .gitignore
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
└── README.md
```

## Fonctionnement de l'architecture RAG

L'application suit un processus RAG composé de deux grandes phases.

### 1. Importation et traitement des documents (Document Ingestion)

- Importation des documents PDF.
- Extraction et nettoyage du contenu textuel.
- Découpage des documents en segments de texte (chunks).
- Génération des représentations vectorielles (embeddings).
- Stockage des embeddings et des métadonnées dans ChromaDB.

### 2. Recherche et génération des réponses (Question Answering)

- Réception d'une question formulée en langage naturel.
- Transformation de la question en représentation vectorielle.
- Recherche et récupération des segments de documents les plus pertinents.
- Transmission du contexte récupéré au modèle de langage (LLM).
- Génération d'une réponse contextualisée à partir du contenu documentaire.

## Feuille de route du développement

Le projet sera réalisé progressivement selon les phases suivantes :

| Phase | Description | État d'avancement |
|---|---|---|
| 01 | Initialisation du projet et conception de l'architecture | En cours |
| 02 | Préparation et configuration de l'environnement de développement | À réaliser |
| 03 | Importation des PDF et extraction du texte | À réaliser |
| 04 | Découpage du texte et génération des embeddings | À réaliser |
| 05 | Intégration de ChromaDB et stockage vectoriel | À réaliser |
| 06 | Développement du pipeline RAG et intégration d'Ollama | À réaliser |
| 07 | Développement du Backend avec FastAPI | À réaliser |
| 08 | Développement de l'interface utilisateur avec Streamlit | À réaliser |
| 09 | Intégration du stockage AWS S3 et du traitement AWS Lambda | À réaliser |
| 10 | Conteneurisation, tests et déploiement | À réaliser |

## Démarrage du projet

Le projet est actuellement en cours de développement.

Les instructions d'installation, de configuration et d'exécution seront ajoutées progressivement au fur et à mesure de l'implémentation des différents composants.

## Améliorations futures

Plusieurs évolutions pourront être intégrées afin d'enrichir les fonctionnalités de l'application :

- Prise en charge de formats documentaires supplémentaires.
- Recherche sémantique sur plusieurs documents.
- Affichage des sources et références utilisées dans les réponses générées.
- Conservation de l'historique des conversations.
- Amélioration de la gestion et de l'organisation des documents.
- Déploiement Cloud et amélioration de la scalabilité de l'application.

## Auteur

**Dalal Machehoul**

Master Informatique – Gouvernance et Transformation Digitale  
Spécialité : Gouvernance Numérique et Ingénierie de Données  
Université Mohammed V de Rabat

**Domaines d'intérêt :** Intelligence Artificielle | RAG | Cloud Computing | Data Engineering | Python

---

*Ce projet est réalisé dans le cadre d'une mise en pratique des concepts du Cloud Computing et de l'intelligence artificielle générative.*
