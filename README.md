# Recherche d'information dans la littérature scientifique

Projet du module MOD 7.2 : classer des articles scientifiques candidats selon leur pertinence pour un article requête.

## État du notebook

Parties traitées : chargement et exploration des données, approche creuse (CountVectorizer, TF-IDF), embeddings `all-MiniLM-L6-v2`, évaluation sur `valid.tsv`, graphe de citations (indicateurs, centralité) et un premier score structurel.

Résultats sur les 700 requêtes annotées :

| Méthode | Précision@5 | AUC moyenne | AUC globale |
|---|---|---|---|
| TF-IDF titre + résumé | 0,6151 | 0,8085 | 0,8011 |
| MiniLM titres | 0,8097 | 0,9595 | à recalculer |
| Graphe (lien direct + Adamic-Adar) | 0,9051 | 0,9539 | 0,9554 |
| Graphe + TF-IDF titre + résumé | 0,9340 | 0,9746 | 0,9744 |

## Démarrage

1. Installer Python et les dépendances : `python -m pip install -r requirements.txt`.
2. Placer les fichiers fournis par le cours dans `dataset_BE2/` : `corpus.jsonl`, `queries.jsonl`, `valid.tsv`, `test_final.tsv`.
3. Ouvrir `recherche_information_litterature_scientifique.ipynb` depuis ce dossier, puis exécuter les cellules dans l'ordre.

Le corpus et les embeddings calculés sont exclus du dépôt. Le corpus contient un fichier dépassant la limite d'un push Git classique. Le notebook génère `embeddings_minilm.pkl` à la première exécution de la partie 4 et le réutilise ensuite.

Reste à faire : modèles thématiques (partie 6), représentations moyennées sur les voisins (partie 8), embeddings sur titre + résumé, combinaison finale et soumission sur `test_final.tsv`.
