# Lab 2 — Représentations vectorielles (BoW, TF-IDF, Embeddings)

## Objectif
Ce lab a pour objectif de transformer un petit corpus de textes en
représentations numériques exploitables, puis d’analyser et comparer
différentes approches de vectorisation :

- Bag-of-Words (BoW)
- TF-IDF
- Embeddings (via une approche alternative TF-IDF + SVD)
- Visualisation en 2D à l’aide de la PCA

L’ensemble du travail est réalisé dans un notebook Jupyter.

---

## Dataset
Petit corpus de critiques de films en anglais :

- Avis positifs (*amazing*, *loved*, *great*…)
- Avis négatifs (*boring*, *hated*…)
- Avis neutres (*okay*)

Le corpus a été volontairement limité afin de faciliter
l’interprétation des matrices et des visualisations.

---

## Prétraitement
Un prétraitement minimal a été appliqué :
- passage en minuscules
- tokenisation
- suppression de la ponctuation

⚠️ Les mots vides (*stopwords*) n’ont pas été retirés afin de rester
cohérent avec les comparaisons BoW / TF-IDF demandées.

---

## 1. Bag-of-Words (BoW)
- Construction du vocabulaire
- Création de la matrice creuse (documents × termes)
- Analyse des fréquences globales
- Visualisation via un barplot

**Limite principale :**
BoW ignore l’ordre des mots et la sémantique, et accorde une importance
élevée aux mots très fréquents (*movie*, *the*, *was*).

---

## 2. TF-IDF
- Construction de la matrice TF-IDF
- Comparaison avec BoW
- Visualisation des scores via une heatmap

**Avantage clé :**
TF-IDF réduit l’importance des termes omniprésents et met en valeur
les mots plus discriminants (*boring*, *amazing*, *plot*).

---

## 3. Comparaison BoW vs TF-IDF
- BoW reflète uniquement la fréquence brute des mots
- TF-IDF corrige ce biais en intégrant une pondération globale (IDF)

Cette différence est clairement visible dans la heatmap TF-IDF.

---

## 4. Embeddings (approche alternative)
Les embeddings pré-entraînés GloVe via Gensim n’ont pas pu être utilisés
en raison d’un problème de compatibilité entre Python 3.14 et le build
du package `gensim` sous Windows.

👉 Une alternative a été mise en place :
- TF-IDF pour représenter les termes
- Réduction dimensionnelle via SVD (Latent Semantic Analysis)
- Obtention de vecteurs denses pour chaque mot

Ces vecteurs permettent :
- le calcul de similarités cosinus
- l’identification de mots proches
- la visualisation en 2D

---

## 5. Visualisation PCA
Les vecteurs de mots ont été projetés en 2D à l’aide d’une PCA.

La visualisation montre :
- des regroupements cohérents de mots positifs (*amazing*, *acting*)
- l’isolement de termes négatifs (*boring*)
- l’éloignement de mots très fréquents (*movie*), peu discriminants

<img width="655" height="192" alt="Screenshot 2026-02-09 005039" src="https://github.com/user-attachments/assets/8194482b-151d-4614-b9ca-7e826dbe96fc" />
<img width="780" height="538" alt="Screenshot 2026-02-09 005108" src="https://github.com/user-attachments/assets/80bca536-8bb7-4142-825b-b031e380e206" />
<img width="800" height="202" alt="Screenshot 2026-02-09 005146" src="https://github.com/user-attachments/assets/c5a7e36d-588d-49e7-af8e-a7a4c1a68071" />
<img width="562" height="436" alt="Screenshot 2026-02-09 005215" src="https://github.com/user-attachments/assets/206f7380-b850-4a92-9ff6-92c7b8febdf4" />
<img width="696" height="548" alt="Screenshot 2026-02-09 004949" src="https://github.com/user-attachments/assets/ac12f1ae-0d2d-4640-8bfa-b520fcb159ee" />
