# Aze-pge3-ml — PGE 3 Machine Learning, Semestre 1

**Équipe : Arthur**
**Dataset : Buy Now Pay Later (BNPL) Credit Risk Dataset**
**Cible : `default_flag`** (binaire, 39 % de positifs)

## Dataset
- **Source** : Kaggle — Buy Now Pay Later (BNPL) Credit Risk Dataset
- **Licence** : usage académique (voir la fiche de déclaration du dataset sur Blackboard)
- **Taille** : 10 345 lignes, 17 colonnes ; fichier dans `data/raw/`.

### Scorecard d'éligibilité
La scorecard d'éligibilité complète a été soumise dans l'enquête Blackboard « Dataset declaration » (vendredi 4 décembre).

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

