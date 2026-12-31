# Aze-pge3-ml — PGE 3 Machine Learning, Semestre 1

**Équipe : Arthur**
**Dataset : Buy Now Pay Later (BNPL) Credit Risk Dataset**
**Cible : `default_flag`** (binaire, 39 % de positifs)

## Dataset
- **Source** : [URL exacte du CSV — remplace]
- **Licence** : [licence du dataset — remplace]
- **Ce que la licence permet** : [académique / commercial — remplace]
- **Taille** : 10 345 lignes, 17 colonnes ; fichier dans `data/raw/`.

### Scorecard d'éligibilité
[Colle ici la scorecard complète]

## Comment lancer tout le projet (une commande)
Depuis la racine du dépôt, avec l'environnement qui a les dépendances de `requirements.txt` :

```bash
python -m jupyter nbconvert --to notebook --execute notebooks/brick_01.ipynb --output /tmp/b1.ipynb && \
python -m jupyter nbconvert --to notebook --execute notebooks/brick_02.ipynb --output /tmp/b2.ipynb && \
python -m jupyter nbconvert --to notebook --execute notebooks/brick_03.ipynb --output /tmp/b3.ipynb && \
python -m jupyter nbconvert --to notebook --execute notebooks/brick_04.ipynb --output /tmp/b4.ipynb && \
python -m jupyter nbconvert --to notebook --execute notebooks/brick_05.ipynb --output /tmp/b5.ipynb && \
python -m jupyter nbconvert --to notebook --execute notebooks/brick_06.ipynb --output /tmp/b6.ipynb && \
python -m jupyter nbconvert --to notebook --execute notebooks/brick_07.ipynb --output /tmp/b7.ipynb && \
python -m jupyter nbconvert --to notebook --execute notebooks/brick_08.ipynb --output /tmp/b8.ipynb
