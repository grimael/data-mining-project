# Segmentation Client par Data Mining

<h3 align="center">
  Transformer des données marketing brutes en segments clients actionnables
</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Python-Data%20Mining-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Machine%20Learning-Clustering-FF6F00?style=for-the-badge" alt="Machine Learning">
  <img src="https://img.shields.io/badge/PCA-Reduction%20de%20dimension-6A5ACD?style=for-the-badge" alt="PCA">
  <img src="https://img.shields.io/badge/Marketing-Customer%20Profiling-00A676?style=for-the-badge" alt="Marketing">
</p>

---

## Vue d'ensemble

Ce projet de Data Mining vise à identifier des profils clients homogènes à partir de données socio-démographiques, comportementales et transactionnelles.
L'objectif est simple : permettre à une équipe marketing de mieux comprendre sa base client, de prioriser ses campagnes et d'adapter ses offres selon la valeur et le comportement de chaque segment.

Le notebook applique une demarche complete :

- exploration et nettoyage des données ;
- création de variables métier pertinentes ;
- normalisation et réduction de dimension avec l'ACP ;
- comparaison de plusieurs modèles de clustering ;
- interprétation business des segments obtenus ;
- recommandations marketing par profil client.

---

## Problème traité

Une entreprise dispose d'informations sur ses clients : revenus, âge, situation familiale, achats par catégorie de produits, canaux d'achat, plaintes et réponses aux campagnes marketing.

La question centrale du projet est :

> Comment regrouper les clients selon leurs comportements afin de mieux orienter les actions marketing ?

Pour y répondre, le projet utilise le clustering non supervisé afin de révéler des groupes naturels sans étiquettes prédéfinies.

---

## Données utilisées

Le dataset principal est [`marketing_campaign.csv`](marketing_campaign.csv). Il contient notamment :

| Famille de variables | Exemples                                                                                                      |
| -------------------- | ------------------------------------------------------------------------------------------------------------- |
| Profil client        | `Year_Birth`, `Education`, `Marital_Status`, `Income`                                                 |
| Foyer                | `Kidhome`, `Teenhome`                                                                                     |
| Historique client    | `Dt_Customer`, `Recency`                                                                                  |
| Dépenses            | `MntWines`, `MntFruits`, `MntMeatProducts`, `MntFishProducts`, `MntSweetProducts`, `MntGoldProds` |
| Canaux d'achat       | `NumWebPurchases`, `NumCatalogPurchases`, `NumStorePurchases`, `NumWebVisitsMonth`                    |
| Campagnes            | `AcceptedCmp1` à `AcceptedCmp5`, `Response`                                                            |
| Satisfaction         | `Complain`                                                                                                  |

---

## Méthodologie

### 1. Nettoyage des données

- Suppression des valeurs manquantes sur `Income`.
- Vérification des doublons.
- Conversion de `Dt_Customer` en format date.
- Détection et suppression des valeurs aberrantes sur `Age` et `Income`.

### 2. Feature engineering

De nouvelles variables ont été construites pour enrichir l'analyse :

| Variable créée   | Description                                                |
| ------------------ | ---------------------------------------------------------- |
| `Age`            | Âge du client à partir de l'année de naissance          |
| `depenses`       | Total des dépenses sur toutes les catégories de produits |
| `vie_avec`       | Situation de vie : seul ou en couple                       |
| `nbre_enfants`   | Nombre total d'enfants et adolescents dans le foyer        |
| `taille_famille` | Taille estimée du foyer                                   |
| `parent`         | Indique si le client a au moins un enfant                  |
| `duree`          | Ancienneté relative du client dans l'entreprise           |

### 3. Preprocessing

- Encodage des variables catégorielles.
- Suppression des variables redondantes ou peu pertinentes pour la segmentation.
- Standardisation des donnees avec `StandardScaler`.

### 4. Réduction de dimension

Une ACP a été appliquée pour projeter les données dans un espace plus compact et plus lisible.

Le projet retient les 4 premières composantes principales, qui expliquent environ 60 % de la variance totale.

### 5. Clustering

Trois approches ont été comparées :

| Modele                   | Objectif                                                   |
| ------------------------ | ---------------------------------------------------------- |
| KMeans                   | Regrouper les clients autour de centroïdes                |
| Agglomerative Clustering | Construire des segments par rapprochements hiérarchiques  |
| DBSCAN                   | Détecter des groupes denses et des observations atypiques |

Le nombre de clusters retenu est de 4, appuyé par la méthode du coude.

---

## Evaluation des modeles

Les modèles ont été comparés avec deux métriques :

- **Silhouette Score** : mesure la cohésion interne et la séparation entre clusters.
- **Davies-Bouldin Index** : mesure la qualité de séparation des groupes, plus faible étant meilleur.

| Modele                   | Silhouette Score | Davies-Bouldin Index |
| ------------------------ | ---------------: | -------------------: |
| Agglomerative Clustering |         0.190975 |             1.618451 |
| KMeans                   |         0.176516 |             2.431709 |
| DBSCAN                   |        -0.162787 |             1.475169 |

Le modèle retenu pour le profiling final est **Agglomerative Clustering**, car il obtient le meilleur score de silhouette et produit des segments interprétables pour l'analyse marketing.

---

## Resultats : les 4 segments clients

| Cluster | Profil                                 | Revenu moyen | Dépenses moyennes | Lecture marketing                |
| ------: | -------------------------------------- | -----------: | -----------------: | -------------------------------- |
|       0 | Consommateurs modestes et peu engagés |       36 103 |                123 | Faible valeur, faible engagement |
|       1 | Bons clients stables et réguliers     |       59 855 |                809 | Segment fidèle et rentable      |
|       2 | Clients premium très dépensiers      |       76 895 |              1 427 | Segment VIP à prioriser         |
|       3 | Clients sensibles ou insatisfaits      |       45 672 |                392 | Segment fragile à surveiller    |

### Cluster 0 - Consommateurs modestes et peu engagés

Clients à revenu plus faible, dépensant peu sur l'ensemble des catégories. Leur engagement est limité, avec peu d'achats web, magasin ou catalogue.

**Action recommandée :** éviter les campagnes coûteuses et privilégier des offres simples, ciblées et peu intensives.

### Cluster 1 - Bons clients stables et réguliers

Clients avec des achats diversifiés et récurrents. Ils utilisent plusieurs canaux et représentent une base solide pour la croissance commerciale.

**Action recommandée :** renforcer la fidélisation avec des offres personnalisées et des avantages récurrents.

### Cluster 2 - Clients premium très dépensiers

Segment à très forte valeur, avec des dépenses élevées dans plusieurs catégories, notamment les produits premium.

**Action recommandée :** proposer des offres exclusives, programmes VIP, ventes privées et recommandations haut de gamme.

### Cluster 3 - Clients sensibles ou insatisfaits

Segment caractérisé par des plaintes. Les clients ont un comportement d'achat modéré mais nécessitent une attention particulière.

**Action recommandée :** analyser les causes d'insatisfaction, améliorer l'expérience client et mettre en place des actions de rétention.

---

## Stack technique

| Domaine                 | Outils                                  |
| ----------------------- | --------------------------------------- |
| Langage                 | Python                                  |
| Manipulation de donnees | Pandas, NumPy                           |
| Visualisation           | Matplotlib, Seaborn                     |
| Preprocessing           | LabelEncoder, StandardScaler            |
| Réduction de dimension | PCA                                     |
| Clustering              | KMeans, AgglomerativeClustering, DBSCAN |
| Evaluation              | Silhouette Score, Davies-Bouldin Index  |
| Notebook                | Jupyter Notebook                        |

---

## Structure du projet

```text
.
├── analyse_projet.ipynb       # Notebook principal d'analyse et de modélisation
├── marketing_campaign.csv     # Jeu de données marketing
├── profiling.pptx             # Presentation du profiling client
├── images/                    # Photos et ressources visuelles du projet
└── README.md                  # Documentation du projet
```

---

## Lancer le projet

### 1. Cloner le depot

```bash
git clone https://github.com/votre-utilisateur/votre-repo.git
cd votre-repo
```

### 2. Installer les dependances

```bash
pip install numpy pandas matplotlib seaborn scikit-learn yellowbrick jupyter
```

### 3. Ouvrir le notebook

```bash
jupyter notebook analyse_projet.ipynb
```

---

## Équipe projet

<table>
  <tr>
    <td align="center">
      <img src="images/bg.jpg" width="120" height="120" alt="COULIBALY ABDOULAYE"><br>
      <strong>COULIBALY ABDOULAYE</strong>
    </td>
    <td align="center">
      <img src="images/houenou.jpg" width="120" height="120" alt="HOUENOU VANGAH ANGE JOSE MARIA"><br>
      <strong>HOUENOU VANGAH ANGE JOSE MARIA</strong>
    </td>
    <td align="center">
      <img src="images/kell.jpg" width="120" height="120" alt="NGOUDJO DEUMAGA KELL YORIC"><br>
      <strong>NGOUDJO DEUMAGA KELL YORIC</strong>
    </td>
    <td align="center">
      <img src="images/photo1.jpg" width="120" height="120" alt="SIPTOUA GRIMA MICHAEL"><br>
      <strong>SIPTOUA GRIMA MICHAEL</strong>
    </td>
  </tr>
</table>

---

## Ce que ce projet demontre

- Capacité à transformer un dataset brut en insights exploitables.
- Maîtrise d'une chaîne complète de Data Mining.
- Utilisation de l'apprentissage non supervise pour resoudre un probleme business.
- Interprétation claire des résultats pour guider la décision marketing.
- Communication des résultats sous forme de notebook et de présentation.

---

## Conclusion

Ce projet montre comment les techniques de Data Mining peuvent aider une entreprise à passer d'une masse de données clients à une segmentation claire, interprétable et directement exploitable.

Au lieu de traiter tous les clients de la même manière, l'entreprise peut maintenant adapter ses campagnes selon la valeur, les habitudes d'achat et le niveau de satisfaction de chaque segment.
