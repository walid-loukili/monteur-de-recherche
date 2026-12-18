# Recherche d'information dans la littérature scientifique

Projet du module MOD 7.2 : classer des articles scientifiques candidats selon leur pertinence pour un article requête.

## Contenu du notebook

Approche creuse (CountVectorizer, TF-IDF), approche dense (`all-MiniLM-L6-v2` sur les titres et sur titre + résumé), modèle thématique (LDA), graphe de citations (indicateurs, centralités), score structurel (lien direct + Adamic-Adar), moyenne des vecteurs sur les voisins, combinaison finale et soumission Kaggle.

Résultats sur les 700 requêtes annotées de `valid.tsv` :

| Méthode | Précision@5 | AUC moyenne | AUC globale |
|---|---|---|---|
| TF-IDF titre + résumé | 0,6151 | 0,8085 | 0,8011 |
| LDA 20 thèmes | 0,5251 | 0,8268 | 0,8270 |
| MiniLM titres | 0,8097 | 0,9595 | 0,9586 |
| MiniLM titre + résumé | 0,8043 | 0,9556 | 0,9549 |
| Graphe (lien direct + Adamic-Adar) | 0,9054 | 0,9539 | 0,9554 |
| Graphe + TF-IDF titre + résumé | 0,9337 | 0,9756 | 0,9746 |
| MiniLM + voisins (alpha = 0,8) | 0,9306 | 0,9920 | 0,9885 |
| MiniLM + voisins + graphe (w = 2) | 0,9591 | 0,9950 | 0,9930 |

La dernière méthode est celle utilisée pour la soumission (`soumission.csv`, généré par la dernière cellule de la partie 8).

## Démarrage

1. Installer Python et les dépendances : `python -m pip install -r requirements.txt`.
2. Placer les fichiers fournis par le cours dans `dataset_BE2/` : `corpus.jsonl`, `queries.jsonl`, `valid.tsv`, `test_final.tsv`, `sample_submission.csv`.
3. Ouvrir `recherche_information_litterature_scientifique.ipynb` depuis ce dossier, puis exécuter les cellules dans l'ordre.

Le corpus et les embeddings calculés sont exclus du dépôt. Le corpus contient un fichier dépassant la limite d'un push Git classique. Le notebook génère `embeddings_minilm.pkl` et `embeddings_minilm_resume.pkl` à la première exécution et les réutilise ensuite.
