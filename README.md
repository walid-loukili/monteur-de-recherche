# Recherche d'information dans la littérature scientifique

Projet du module MOD 7.2 : classer des articles scientifiques candidats selon leur pertinence pour un article requête.

## État du notebook

Les parties 1 à 5 sont complétées : chargement et exploration des données, représentation creuse des titres, recherche par similarité cosinus, embeddings avec `all-MiniLM-L6-v2`, classement et évaluation sur `valid.tsv`.

Résultats moyens sur 700 requêtes annotées : précision@5 0,8097 ; rappel@5 0,8217 ; F-mesure@5 0,8147 ; AUC 0,9595.

## Démarrage

1. Installer Python et les dépendances : `python -m pip install -r requirements.txt`.
2. Placer les fichiers fournis par le cours dans `dataset_BE2/` : `corpus.jsonl`, `queries.jsonl`, `valid.tsv`.
3. Ouvrir `recherche_information_litterature_scientifique.ipynb` depuis ce dossier, puis exécuter les cellules dans l'ordre.

Le corpus et les embeddings calculés sont exclus du dépôt. Le corpus contient un fichier dépassant la limite d'un push Git classique. Le notebook génère `embeddings_minilm.pkl` à la première exécution de la partie 4 et le réutilise ensuite.

Les parties 6 à 8 restent à traiter.
