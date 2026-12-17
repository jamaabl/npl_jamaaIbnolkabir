# Détection de plagiat par les techniques NLP

## 1. Présentation du projet

Ce projet académique consiste à développer une application
de détection de plagiat basée sur les techniques de
traitement automatique du langage naturel (NLP).

L'application permet de comparer un document suspect avec
un corpus de documents de référence afin d'identifier
les passages présentant une forte similarité textuelle.

## 2. Objectifs

- Nettoyer et normaliser les documents textuels.
- Appliquer les techniques de prétraitement NLP.
- Segmenter les documents en passages.
- Représenter les textes par des N-grammes de caractères.
- Utiliser MinHash pour représenter les segments.
- Estimer la similarité de Jaccard.
- Détecter les passages potentiellement plagiés.
- Présenter les résultats dans une interface graphique.
- Évaluer les performances du modèle.

## 3. Méthodologie

Le système repose sur les étapes suivantes :

1. Acquisition des documents.
2. Nettoyage et normalisation du texte.
3. Tokenisation et suppression des stopwords.
4. Segmentation des documents.
5. Extraction des N-grammes de caractères (k = 3).
6. Génération des signatures MinHash (128 permutations).
7. Estimation de la similarité de Jaccard.
8. Comparaison avec un seuil de détection.
9. Affichage des correspondances détectées.

### Similarité de Jaccard

La similarité de Jaccard mesure le degré de ressemblance
entre deux ensembles de N-grammes.

J(A, B) = |A ∩ B| / |A ∪ B|

Le score est compris entre 0 et 1 :

- 0 : aucune similarité.
- 1 : similarité maximale.

MinHash permet d'estimer cette similarité à partir
de signatures compactes.

Le seuil de détection par défaut du modèle est de 0,5.

## 4. Technologies utilisées

- Python 3.14
- CustomTkinter
- NLTK
- Datasketch
- Scikit-learn
- Pandas
- Hugging Face Datasets
- PyPDF
- Python-docx
- Openpyxl
- uv

## 5. Structure du projet

```text
projet/
├── .venv/
├── data/
│   └── pan-plagiarism-corpus-2011/
├── src/
│   └── projet/
│       ├── app.py
│       ├── data.py
│       ├── data_loader.py
│       ├── dataset_generation.py
│       ├── download_data.py
│       ├── evaluation.py
│       ├── evaluation_reelle.py
│       ├── historique.json
│       ├── main.py
│       ├── model.py
│       ├── preprocess.py
│       ├── representation.py
│       ├── test_detection.py
│       ├── test_etape2.py
│       ├── test_etape3.py
│       ├── test_etape4.py
│       └── test_etape5.py
├── dataset_plagiat.csv
├── .python-version
├── pyproject.toml
├── uv.lock
└── README.md
```

## 6. Description des modules principaux

| Module | Description |
|---|---|
| app.py | Interface graphique de l'application |
| main.py | Pipeline principal de traitement NLP |
| preprocess.py | Nettoyage, tokenisation et segmentation |
| representation.py | N-grammes et signatures MinHash |
| model.py | Détection par similarité de Jaccard |
| data_loader.py | Chargement des documents locaux |
| dataset_generation.py | Génération du dataset |
| download_data.py | Téléchargement des données |
| evaluation.py | Calcul des métriques d'évaluation |
| evaluation_reelle.py | Script d'évaluation sur le corpus |
| historique.json | Historique des analyses |

## 7. Dataset

Le projet utilise le corpus PAN Plagiarism Corpus 2011,
constitué de documents sources et de documents suspects.

Les fichiers XML contiennent les annotations associées
aux documents.

Le fichier dataset_plagiat.csv contient les références
des documents utilisées pour l'évaluation.

## 8. Installation

### Prérequis

- Python 3.14 ou supérieur.
- Gestionnaire de projets Python uv.

### Installation des dépendances

Depuis le dossier racine du projet :

```bash
uv sync
```

### Ressources NLTK

Les ressources nécessaires au prétraitement peuvent être
installées avec :

```bash
uv run python -m nltk.downloader punkt punkt_tab stopwords
```

## 9. Lancement de l'application

Sous Windows, depuis le dossier racine du projet :

```powershell
.\.venv\Scripts\python.exe .\src\projet\app.py
```

Il est également possible d'utiliser uv :

```bash
uv run python src/projet/app.py
```

## 10. Utilisation

1. Lancer l'application.
2. Charger un document suspect.
3. Sélectionner un dossier contenant le corpus de référence.
4. Configurer les paramètres de détection.
5. Lancer l'analyse.
6. Consulter les scores de similarité.
7. Examiner les correspondances détectées.
8. Consulter l'historique des analyses.

### Formats de documents

- TXT
- PDF
- DOCX
- XLSX
- XLS (selon les dépendances disponibles)

## 11. Fonctionnalités

- Interface graphique avec CustomTkinter.
- Analyse de documents.
- Comparaison avec un corpus de référence.
- Configuration du seuil de détection.
- Configuration de la taille des segments.
- Limitation du nombre de fichiers à analyser.
- Affichage des scores de similarité.
- Barre de progression.
- Statistiques de détection.
- Historique des analyses.

## 12. Évaluation

Les métriques utilisées pour l'évaluation sont :

- Précision (Precision).
- Rappel (Recall).
- F1-score.
- Matrice de confusion.

Pour exécuter le test du module d'évaluation :

```powershell
.\.venv\Scripts\python.exe .\src\projet\evaluation.py
```

## 13. Résultats des tests fonctionnels

| Type de comparaison | Résultat observé |
|---|---|
| Copie exacte | Similarité de 100 % |
| Texte différent | Aucune correspondance signalée |
| Texte reformulé | Non détecté lors du test réalisé |

Ces résultats correspondent à des tests fonctionnels
simples et ne constituent pas une évaluation globale
des performances du modèle.

## 14. Limites

Le système repose principalement sur la similarité
lexicale entre les textes.

La détection des reformulations profondes, des synonymes
et des traductions reste limitée.

Un score élevé de similarité constitue un indice de
plagiat potentiel et non une preuve définitive.

## 15. Conclusion

Ce projet met en pratique les principales techniques
de traitement automatique du langage naturel, notamment
le prétraitement, la segmentation, les N-grammes,
MinHash et la similarité de Jaccard.

L'application propose une interface graphique permettant
d'analyser des documents et d'identifier les passages
présentant une similarité textuelle importante.

## 16. Auteur

Jamaa Ibnolkabir

Projet académique — Traitement automatique du langage
naturel (NLP).