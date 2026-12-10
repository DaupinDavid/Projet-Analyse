# Analyse des commandes et avis clients – Olist (e-commerce brésilien)

Projet réalisé dans le cadre du cours *Python – Analyse de données* (HETIC).

## Problématique

Les délais de livraison sont-ils respectés, et un retard fait-il baisser la satisfaction des clients ?

1. Quelle part des commandes est réellement livrée, et que se passe-t-il pour les autres ?
2. Les délais de livraison annoncés sont-ils respectés ?
3. Un retard de livraison fait-il baisser la note ?
4. Comment évoluent le nombre de commandes et la note moyenne mois par mois ?

## Données

- **Source :** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle)
- **Licence :** CC BY-NC-SA 4.0
- **Fichiers utilisés :** `olist_orders_dataset.csv` et `olist_order_reviews_dataset.csv`
- **Période :** septembre 2016 à octobre 2018

Les fichiers bruts sont dans `data/raw/` et les fichiers nettoyés dans `data/processed/`.

## Structure du projet

```
Projet-Analyse/
├── data/
│   ├── raw/              # données brutes Kaggle
│   └── processed/        # données nettoyées (générées par le notebook 02)
├── notebooks/
│   ├── 01_exploration.ipynb
│   ├── 02_nettoyage.ipynb
│   └── 03_analyse.ipynb
├── figures/              # graphiques exportés
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation

```bash
git clone https://github.com/DaupinDavid/Projet-Analyse.git
cd Projet-Analyse
pip install -r requirements.txt
```

## Exécution

Lancer les notebooks dans l'ordre (Restart & Run All) :

1. `01_exploration.ipynb` : découverte des données
2. `02_nettoyage.ipynb` : nettoyage et export vers `data/processed/`
3. `03_analyse.ipynb` : réponses aux 4 questions

## Principaux résultats

- **97 %** des commandes sont livrées (note moyenne 4,16/5). Les commandes non reçues obtiennent au plus 2,5/5.
- Les délais annoncés sont respectés dans **91,6 %** des cas : Olist annonce 24 jours en médiane pour 10 jours réels.
- Un retard fait chuter la note de **4,29/5 à 2,27/5**, dès 1 à 3 jours de retard.
- Les commandes ont été multipliées par **8** entre janvier 2017 et août 2018. Les baisses de note suivent les hausses de retards (corrélation de **−0,84**).

![Note selon le retard](figures/7_note_selon_retard.png)

![Évolution mensuelle](figures/8_evolution_mensuelle.png)

## Limites

- Seules 2 tables sont utilisées : les produits, les vendeurs et les régions ne sont pas analysés.
- Les mois incomplets (2016, septembre-octobre 2018) sont exclus de l'analyse mensuelle.
- Le dépassement des commandes en cours est calculé par rapport à la dernière date du dataset (17/10/2018).
- Pour les 551 commandes ayant plusieurs avis, seul le plus récent est conservé.
- Une corrélation ne prouve pas une causalité.