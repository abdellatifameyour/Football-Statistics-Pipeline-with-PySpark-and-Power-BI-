# ⚽ Football Statistics Pipeline with PySpark and Power BI

## 📖 Description du projet

Ce projet de Data Engineering a pour objectif de construire un pipeline analytique complet permettant d'exploiter des données de matchs de football de la Bundesliga entre les saisons 2000 et 2015.

À l'aide de PySpark, les données sont nettoyées, transformées et agrégées afin de calculer différents indicateurs de performance par équipe et par saison. Les résultats sont ensuite sauvegardés au format Parquet partitionné pour optimiser les performances de stockage et d'analyse.

Enfin, les données sont visualisées à travers Python et Power BI afin d'identifier les équipes les plus performantes et les champions de chaque saison.

---

## 🎯 Objectifs

* Charger et préparer des données de football avec PySpark.
* Calculer des statistiques avancées par équipe et par saison.
* Identifier automatiquement les champions de chaque saison.
* Stocker les résultats dans des fichiers Parquet optimisés.
* Réaliser des visualisations analytiques.
* Construire un tableau de bord interactif dans Power BI.

---

## 🛠️ Technologies utilisées

* Python
* PySpark
* Pandas
* Matplotlib
* Seaborn
* Apache Spark
* Parquet
* Power BI
* Google Colab
* Databricks (Bonus)

---

## 📂 Structure du projet

```text
football-data-engineering/
│
├── data/
│   └── football_matches.csv
│
├── notebooks/
│   └── football_pipeline.ipynb
│
├── output/
│   ├── football_stats_partitioned/
│   └── football_top_teams/
│
├── dashboards/
│   └── football_dashboard.pbix
│
├── images/
│   └── visualizations/
│
├── README.md
└── requirements.txt
```

---

## ⚙️ Étapes du pipeline

### 1. Chargement des données

* Import du fichier CSV.
* Création d'un DataFrame PySpark.
* Analyse des colonnes disponibles.
* Nettoyage et renommage des colonnes.

### 2. Création de variables métier

Création des colonnes :

* HomeTeamWin
* AwayTeamWin
* GameTie

Ces variables permettent d'identifier le résultat de chaque rencontre.

### 3. Filtrage des données

Conservation uniquement :

* Bundesliga (Div = D1)
* Saisons comprises entre 2000 et 2015

### 4. Calcul des statistiques

Création de deux DataFrames :

#### Statistiques à domicile

* Matchs joués
* Victoires
* Défaites
* Matchs nuls
* Buts marqués
* Buts encaissés

#### Statistiques à l'extérieur

* Matchs joués
* Victoires
* Défaites
* Matchs nuls
* Buts marqués
* Buts encaissés

### 5. Fusion des données

Jointure des DataFrames :

```python
df_home_matches
+
df_away_matches
=
df_merged
```

### 6. Création des indicateurs avancés

Calcul des métriques :

* GoalsScored
* GoalsAgainst
* Win
* Loss
* Tie
* GoalDifferentials
* WinPercentage
* GoalsPerGame
* GoalsAgainstPerGame

### 7. Classement des équipes

Utilisation des Window Functions PySpark :

* Partition par saison
* Classement selon :

  * WinPercentage
  * GoalDifferentials

Création de la colonne :

```python
TeamPosition
```

### 8. Identification des champions

Filtrage :

```python
TeamPosition = 1
```

Chaque équipe classée première est considérée comme championne de sa saison.

---

## 💾 Sauvegarde des résultats

### Dataset complet

```text
football_stats_partitioned
```

Format :

```text
Parquet partitionné par Season
```

### Dataset des champions

```text
football_top_teams
```

Format :

```text
Parquet
```

---

## 📊 Visualisations réalisées

### 1. Pourcentage de victoires des champions

Analyse de la domination des équipes championnes.

### 2. Nombre de buts marqués

Comparaison offensive des champions.

### 3. Différence de buts

Mesure de la performance globale des équipes gagnantes.

---

## 📈 Tableau de bord Power BI

Le dashboard permet :

* Analyse des performances par équipe.
* Analyse par saison.
* Comparaison des buts marqués et encaissés.
* Visualisation des champions.
* Exploration interactive grâce aux filtres dynamiques.

### KPIs affichés

* Nombre de victoires
* Nombre de défaites
* Nombre de matchs nuls
* Pourcentage de victoires
* Buts marqués
* Buts encaissés
* Différence de buts
* Classement final

---

## 🚀 Bonus Databricks

Le pipeline peut également être exécuté sur Databricks afin de :

* Comparer les temps d'exécution.
* Tester la scalabilité de Spark.
* Visualiser les résultats directement dans les notebooks Databricks.

---

## 📌 Résultats attendus

À la fin du projet, il est possible de :

* Identifier les champions de Bundesliga entre 2000 et 2015.
* Analyser les performances des équipes.
* Construire des indicateurs sportifs avancés.
* Exploiter efficacement les données avec PySpark et Power BI.

---

## 👨‍💻 Auteur

Projet réalisé dans le cadre d'une étude de Data Engineering et Data Analytics avec PySpark, Parquet et Power BI.
