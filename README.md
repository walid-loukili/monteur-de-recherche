# Recherche d'information dans la littérature scientifique

Projet du module MOD 7.2 : classer des articles scientifiques candidats selon leur pertinence pour un article requête.

Auteurs : Walid Loukili, Yassir Manchour.

## Contenu du notebook

Approche creuse (CountVectorizer, TF-IDF), approche dense (`all-MiniLM-L6-v2` sur les titres et sur titre + résumé), modèle thématique (LDA), graphe de citations (indicateurs, centralités), score structurel (lien direct + Adamic-Adar), moyenne des vecteurs sur les voisins, combinaison finale et soumission Kaggle.

Résultats sur les 700 requêtes annotées de `valid.tsv` :

| Méthode                        | Précision@5 | AUC moyenne | AUC globale |
|---------------------------------------|--------|--------|--------|
| TF-IDF titre + résumé                 | 0,6151 | 0,8085 | 0,8011 |
| LDA 20 thèmes                         | 0,5251 | 0,8268 | 0,8270 |
| MiniLM titres                         | 0,8097 | 0,9595 | 0,9586 |
| MiniLM titre + résumé                 | 0,8043 | 0,9556 | 0,9549 |
| Graphe (lien direct + Adamic-Adar)    | 0,9054 | 0,9539 | 0,9554 |
| Graphe + TF-IDF titre + résumé        | 0,9337 | 0,9756 | 0,9746 |
| MiniLM + voisins (alpha = 0,8)        | 0,9306 | 0,9920 | 0,9885 |
| MiniLM + voisins + graphe (w = 2)     | 0,9591 | 0,9950 | 0,9930 |

La dernière méthode est celle utilisée pour la soumission (`soumission.csv`, généré par la dernière cellule de la partie 8).

## Quelques précisions à propos de nos choix et des points délicats :

- **AUC globale** : en plus de l'AUC moyenne par requête, on calcule l'AUC sur toutes les paires mélangées, comme Kaggle. Il faut donc des scores comparables d'une requête à l'autre.
- **Requêtes** : elles n'ont que leur titre. C'est pour ça que MiniLM sur les titres fait un peu mieux que sur titre + résumé.
- **Graphe** : construit à partir de `references` et `cited_by`, en ne gardant que les articles présents dans la base, puis utilisé en non orienté. L'intermédiarité est approchée sur 300 noeuds, le calcul exact est trop long.
- **Moyenne sur les voisins** : vecteur = (1 - alpha) × son vecteur + alpha × moyenne des voisins, avec alpha = 0,8. Les requêtes sont aussi moyennées, ce qui rapproche leur vecteur des articles qu'elles citent. Les noeuds isolés gardent leur vecteur.
- **Combinaison** : le score de graphe n'est pas à la même échelle que le cosinus, son poids w est choisi sur `valid.tsv`.
- **Soumission** : `sample_submission.csv` n'a pas les lignes dans le même ordre que `test_final.tsv`, on part donc de ce fichier pour que chaque `RowId` reçoive le bon score.

## Démarrage

1. Installer Python et les dépendances : `python -m pip install -r requirements.txt`.
2. Placer les fichiers fournis par le cours dans `dataset_BE2/` : `corpus.jsonl`, `queries.jsonl`, `valid.tsv`, `test_final.tsv`, `sample_submission.csv`.
3. Ouvrir `recherche_information_litterature_scientifique.ipynb` depuis ce dossier, puis exécuter les cellules dans l'ordre.

Le corpus et les embeddings calculés sont exclus du dépôt. Le corpus contient un fichier dépassant la limite d'un push Git classique. Le notebook génère `embeddings_minilm.pkl` et `embeddings_minilm_resume.pkl` à la première exécution et les réutilise ensuite.
