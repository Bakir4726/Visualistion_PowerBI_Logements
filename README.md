# Visualisation Airbnb - Paris et Montreal

## Aperçu

Ce dépôt contient un rapport Power BI consacré à l'exploration de données Airbnb sur deux villes : **Paris** et **Montreal**.

Le projet vise à comparer plusieurs indicateurs clés comme :

- le prix
- le nombre d'avis
- la disponibilité annuelle
- la répartition des logements par hôte ou par zone

Le fichier principal du projet est :

- `Visualisation logements.pbix`

## Objectif du projet

L'objectif est de proposer un tableau de bord interactif permettant :

- d'obtenir une vue synthétique des données
- de filtrer l'analyse par hôte et par ville
- de comparer Paris et Montreal
- d'explorer l'évolution temporelle de certains indicateurs

## Structure du rapport

Le rapport est organisé en **3 pages**.

### 1. Analyses

Page de synthèse globale du projet.

Elle contient notamment :

- deux slicers : `Hôte` et `ville`
- des cartes KPI sur le nombre de reviews, le nombre de logements et le total des prix
- un graphique en secteurs sur la répartition du `prix_total` par ville
- un treemap sur le nombre de logements par hôte
- une carte géographique centrée sur les villes

Cette page sert surtout de porte d'entrée pour naviguer rapidement dans les principaux indicateurs du modèle `airbnb`.

### 2. Paris

Page dédiée à l'analyse de la ville de **Paris**.

Les visuels identifiés dans le rapport montrent :

- un indicateur agrégé sur le volume d'avis
- un indicateur de comptage des annonces à partir du champ `Prix`
- un indicateur de disponibilité annuelle (`availability_365`)
- un graphique par `Quartier`
- un graphique temporel piloté par l'année de `last_review`

### 3. Montreal

Page dédiée à l'analyse de **Montreal**.

Les visuels identifiés montrent :

- un indicateur agrégé sur le volume d'avis
- un indicateur agrégé sur les prix
- un indicateur de disponibilité annuelle (`availability_365`)
- un slicer par année (`last_review`)
- un graphique temporel sur l'évolution des prix par année

## Modèle de données observé

Le rapport s'appuie sur deux logiques de modélisation visibles dans le fichier Power BI :

- deux tables dédiées aux villes : `Paris` et `Montreal`
- un modèle plus structuré autour des tables `airbnb`

Tables `airbnb` détectées :

- `airbnb dim_hote`
- `airbnb dim_localisation`
- `airbnb dim_logement`
- `airbnb dim_temps`
- `airbnb dim_type`
- `airbnb faits_logement`
- `airbnb faits_reviews`

Cela suggère un mélange entre :

- une approche par tables villes pour certaines pages
- une approche en schéma dimensionnel pour la page de synthèse

## Analyse rapide de la visualisation

### Points forts

- La séparation en trois pages rend la lecture du rapport claire.
- Les filtres facilitent l'exploration interactive.
- Les KPI et les graphiques permettent une lecture rapide des tendances principales.
- La comparaison Paris / Montreal donne une structure simple à comprendre sur GitHub comme dans Power BI.

### Limites observées

- Le dépôt contient uniquement le fichier `.pbix` : les jeux de données sources ne sont pas versionnés.
- Une visualisation de la page **Montreal** semble encore référencer la table `Paris` (`Quartier` / `Prix`), ce qui mérite une correction avant publication finale.
- Certains indicateurs n'ont pas de libellé explicite directement visible dans la structure interne du rapport.
- GitHub ne permet pas de prévisualiser un fichier Power BI : il faut ouvrir le projet dans Power BI Desktop.

## Ouvrir le projet

1. Installer **Power BI Desktop**.
2. Ouvrir le fichier `Visualisation logements.pbix`.
3. Explorer les pages `Analyses`, `Paris` et `Montreal`.

## Contenu du dépôt

- `Visualisation logements.pbix` : rapport Power BI principal
- `README.md` : documentation du projet

## Améliorations possibles

- ajouter des captures d'écran du dashboard dans le dépôt
- ajouter les sources de données ou au minimum un dictionnaire des champs
- harmoniser les noms des indicateurs entre les pages
- corriger la visualisation de Montreal qui pointe encore vers `Paris`
- documenter la méthode de préparation des données

## Outil utilisé

- Microsoft Power BI

## Remarque

Ce README a été rédigé à partir de l'analyse de la structure interne du fichier `.pbix` présent dans le dépôt. Il décrit donc le projet tel qu'il est actuellement versionné.
# Visualistion_PowerBI_Logements
# Visualistion_PowerBI_Logements
