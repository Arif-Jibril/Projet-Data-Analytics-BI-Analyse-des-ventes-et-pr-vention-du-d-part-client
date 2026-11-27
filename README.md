# Projet Data Analytics & BI : Analyse des ventes et prévention du départ client

* **Auteur :** Arif Jibril
* **Établissement :** Geneva Institute of Technology
* **Période de réalisation :** 23 au 27 novembre 2026
* **Outils utilisés :** Python (`Pandas`, `Scikit-learn`, `SQLAlchemy`), `n8n`, PostgreSQL (`pgAdmin 4`), Power BI Desktop (`DAX`, `RLS`), `draw.io`, `Git`

---

## 1. Présentation du projet et problématique

### 1.1 Contexte
Aujourd’hui, les entreprises commerciales récoltent chaque jour énormément de données sur leurs ventes, leurs produits et leurs clients (exports CSV, historiques de commandes, fichiers clients). Le problème, c’est que ces fichiers sont souvent dispersés, incomplets et traités à la main sur Excel. Cela prend beaucoup de temps, crée des erreurs de calcul sur les chiffres clés (KPI) et empêche de voir à temps quels clients risquent de quitter l'entreprise (*churn*).

### 1.2 Problématique
> **Comment transformer des fichiers de ventes bruts en un système automatisé, fiable et sécurisé permettant de suivre l'activité commerciale et d'identifier à l'avance les clients qui risquent de partir ?**

### 1.3 Objectifs du projet
1. **Automatiser le nettoyage (ETL) :** Récupérer et nettoyer automatiquement plus de 50 000 lignes de transactions en Python, en isolant les lignes erronées sans bloquer le traitement.
2. **Organiser les données (SQL / PostgreSQL) :** Stocker les données proprement dans une base normalisée (**3NF**), puis les structurer en **schéma en étoile** pour accélérer les analyses.
3. **Anticiper les départs clients (Python) :** Classer les clients selon leurs habitudes d'achat (méthode **RFM**) et calculer leur probabilité de départ (*churn*).
4. **Créer un outil d'aide à la décision (Power BI) :** Construire un tableau de bord clair en 3 pages avec des indicateurs dynamiques (**DAX**) et une gestion des droits d'accès (**RLS**).

### 1.4 Protection des données (Conformité nLPD / RGPD)
Conformément à la **nouvelle Loi fédérale sur la protection des données (nLPD)** en Suisse, aucune donnée permettant d'identifier directement une personne (nom, prénom, e-mail en clair) n'est conservée dans l'outil d'analyse. Les identifiants clients sont pseudonymisés dès l'étape de nettoyage grâce à un hachage cryptographique (**SHA-256**).

---

## 2. Architecture globale de la solution

Pour que le projet soit propre, maintenable et proche des standards demandés en entreprise, le traitement des données est découpé en **4 étapes distinctes** :

1. **Sources de données (Raw Data) :** Fichiers bruts au format CSV contenant l'historique des commandes, le catalogue produits et les informations clients.
2. **Nettoyage et chargement (ETL Python + n8n) :** Un script Python vérifie la qualité des données, anonymise les informations personnelles et envoie les données propres dans PostgreSQL. Le workflow est orchestré automatiquement via `n8n`.
3. **Stockage et modélisation (PostgreSQL) :**
   * Le schéma `core` (modèle normalisé **3NF**) garantit que les données sont bien rangées et sans doublons.
   * Le schéma `datamart` (**Schéma en étoile**) prépare les tables pour la Business Intelligence.
4. **Analyse prédictive et visualisation (Python + Power BI) :** Python calcule les scores de fidélité et de risque de départ pour chaque client, puis Power BI se connecte à PostgreSQL pour afficher les graphiques interactifs.

```mermaid
flowchart LR
    A[ventes_brutes.csv<br>52 137 lignes] --> B[Script Python ETL<br>Nettoyage + SHA-256 nLPD]
    B -->|Anomalies| C[rejets_etl.csv]
    B --> D[(PostgreSQL<br>staging -> core 3NF)]
    D --> E[(PostgreSQL<br>datamart Étoile)]
    E <--> F[Python ML<br>RFM + Score Churn]
    E --> G[Power BI<br>DAX + RLS + 3 Vues]
```

---

## 3. Préparation, nettoyage et automatisation des données (ETL)

### 3.1 Présentation des données sources
Le jeu de données utilisé regroupe l'historique des ventes sur **2 ans minimum** (indispensable pour comparer les performances d'une année sur l'autre). Il comprend :
* **Identifiants :** Numéro de commande, identifiant client, référence produit.
* **Informations temporelles :** Date de commande, date d'expédition.
* **Informations commerciales :** Catégorie de produit, quantité achetée, prix unitaire, remise accordée, coût d'achat, pays et région du client.

### 3.2 Règles de nettoyage appliquées (Data Quality)
Avant d'envoyer les données dans la base, le script Python applique 5 contrôles automatiques :
1. **Suppression des doublons exacts** sur les lignes de commandes.
2. **Contrôle des clés obligatoires :** Toute ligne sans numéro de commande ou sans identifiant produit est rejetée.
3. **Cohérence des montants et quantités :** Les lignes avec une quantité $\le 0$ ou un prix négatif sont écartées et enregistrées dans un fichier de log (`rejets_etl.csv`) pour vérification.
4. **Standardisation des formats :** Conversion des dates au format standard ISO (`YYYY-MM-DD`) et nettoyage des espaces inutiles dans les textes.
5. **Anonymisation (nLPD) :** Transformation de l'identifiant et de l'e-mail client en code unique anonymisé via **SHA-256**.

### 3.3 Extrait du script ETL en Python

```python
import hashlib
import pandas as pd
from sqlalchemy import create_engine

# 1. Extraction des données brutes
df = pd.read_csv("data/ventes_brutes.csv", encoding="utf-8")
initial_rows = len(df)

# 2. Séparation des lignes invalides (Data Quality Log)
condition_valide = (
    df["order_id"].notna()
    & df["customer_id"].notna()
    & (df["quantity"] > 0)
    & (df["unit_price"] > 0)
)
df_rejets = df[~condition_valide].copy()
df_rejets.to_csv("logs/rejets_etl.csv", index=False)

df_clean = df[condition_valide].drop_duplicates().copy()

# 3. Nettoyage des types et calcul du chiffre d'affaires / marge
df_clean["order_date"] = pd.to_datetime(df_clean["order_date"], errors="coerce")
df_clean = df_clean.dropna(subset=["order_date"])
df_clean["ca_ligne"] = df_clean["quantity"] * df_clean["unit_price"] * (1 - df_clean["discount"])
df_clean["marge_ligne"] = df_clean["ca_ligne"] - (df_clean["quantity"] * df_clean["unit_cost"])

# 4. Pseudonymisation SHA-256 (Conformité nLPD)
def hash_id(val):
    return hashlib.sha256(str(val).encode("utf-8")).hexdigest()[:16]

df_clean["client_hash_id"] = df_clean["customer_id"].apply(hash_id)
df_clean = df_clean.drop(columns=["customer_id", "customer_name", "customer_email"], errors="ignore")

# 5. Chargement dans PostgreSQL (schéma staging)
engine = create_engine("postgresql://postgres:motdepasse@localhost:5432/bi_retail")
df_clean.to_sql("stg_ventes", engine, schema="staging", if_exists="replace", index=False)

print(f"Lignes lues : {initial_rows} | Chargées : {len(df_clean)} | Rejetées : {len(df_rejets)}")
```

![image](https://hackmd.io/_uploads/Sk0sXcBkXe.png)


![image](https://hackmd.io/_uploads/B1FvHqHkQx.png)


### 3.4 Automatisation du pipeline avec n8n
Pour éviter de lancer le script à la main chaque matin, un workflow **n8n** déclenche automatiquement le pipeline à heure fixe (tous les jours à 06h00), exécute le script Python, vérifie qu'aucune erreur n'est survenue et envoie une notification récapitulative.

![image](https://hackmd.io/_uploads/HJC0eCHkmx.png)


---

## 4. Base de données et modélisation sous PostgreSQL

### 4.1 Pourquoi utiliser deux modèles de données ?
* **Le modèle normalisé (3NF — schéma `core`) :** Sert à stocker les données sans répétition. Par exemple, le nom d'un produit n'est enregistré qu'une seule fois dans la table `produits`. Cela évite les incohérences lors des mises à jour.
* **Le modèle en étoile (Star Schema — schéma `datamart`) :** Sert à simplifier et accélérer les requêtes d'analyse et Power BI. On place les chiffres (ventes, quantités, marges) au centre dans une **table de faits**, entourée par les **tables de dimensions** (qui, quoi, quand, où).

### 4.2 Modèle relationnel normalisé (3NF)
Le schéma `core` est composé de 5 tables liées par des clés primaires (`PK`) et étrangères (`FK`) :
* `core.regions` : Liste des pays et zones commerciales.
* `core.clients` : Clients pseudonymisés rattachés à une région.
* `core.categories` : Catégories et sous-catégories de produits.
* `core.produits` : Catalogue des produits avec leur coût unitaire.
* `core.commandes` et `core.lignes_commande` : Détail de chaque transaction.



### 4.3 Modèle décisionnel en étoile (Star Schema)
Le schéma `datamart` est directement consommé par Power BI :
* **Table de faits centrale :** `datamart.fact_ventes` (contient les mesures chiffrées et les clés vers les dimensions).
* **Dimensions :**
  * `datamart.dim_temps` (date, année, trimestre, mois, jour de la semaine).
  * `datamart.dim_client` (identifiant anonymisé, segment RFM, score de churn).
  * `datamart.dim_produit` (nom du produit, catégorie, sous-catégorie).
  * `datamart.dim_geographie` (ville, région, pays).

```mermaid
erDiagram
    fact_ventes }o--|| dim_temps : date_id
    fact_ventes }o--|| dim_client : client_hash_id
    fact_ventes }o--|| dim_produit : product_id
    fact_ventes }o--|| dim_geographie : geo_id
```

### 4.4 Dictionnaire des données (Schéma `datamart`)

| Table | Colonne | Type SQL | Clé / Contrainte | Description simple |
| :--- | :--- | :--- | :--- | :--- |
| `fact_ventes` | `vente_id` | `SERIAL` | `PRIMARY KEY` | Identifiant unique de la ligne de vente |
| `fact_ventes` | `order_id` | `VARCHAR(30)` | `NOT NULL` | Numéro de la commande d'origine |
| `fact_ventes` | `date_id` | `INT` | `FK -> dim_temps` | Date de la commande au format `YYYYMMDD` |
| `fact_ventes` | `client_hash_id` | `VARCHAR(16)` | `FK -> dim_client` | Identifiant client pseudonymisé (SHA-256) |
| `fact_ventes` | `produit_id` | `VARCHAR(20)` | `FK -> dim_produit` | Référence du produit vendu |
| `fact_ventes` | `geo_id` | `INT` | `FK -> dim_geographie` | Identifiant de la zone géographique |
| `fact_ventes` | `quantite` | `INT` | `CHECK (quantite > 0)` | Nombre d'unités achetées |
| `fact_ventes` | `ca_net` | `NUMERIC(12,2)` | `NOT NULL` | Chiffre d'affaires après remise (en CHF) |
| `fact_ventes` | `marge_brute` | `NUMERIC(12,2)` | `NOT NULL` | Bénéfice brut dégagé sur la ligne (en CHF) |
| `dim_client` | `segment_rfm` | `VARCHAR(30)` | `NOT NULL` | Catégorie client (*Champion*, *À risque*, etc.) |
| `dim_client` | `proba_churn` | `NUMERIC(5,4)` | `NOT NULL` | Probabilité de départ calculée par Python (0 à 1) |

### 4.5 Création des tables, index et requêtes SQL analytiques

#### Création du Datamart et optimisation par indexation
```sql
CREATE SCHEMA IF NOT EXISTS datamart;

CREATE TABLE datamart.fact_ventes (
    vente_id SERIAL PRIMARY KEY,
    order_id VARCHAR(30) NOT NULL,
    date_id INT NOT NULL REFERENCES datamart.dim_temps(date_id),
    client_hash_id VARCHAR(16) NOT NULL REFERENCES datamart.dim_client(client_hash_id),
    produit_id VARCHAR(20) NOT NULL REFERENCES datamart.dim_produit(produit_id),
    geo_id INT NOT NULL REFERENCES datamart.dim_geographie(geo_id),
    quantite INT NOT NULL CHECK (quantite > 0),
    ca_net NUMERIC(12,2) NOT NULL,
    marge_brute NUMERIC(12,2) NOT NULL
);

-- Index sur les clés étrangères pour accélérer les jointures et le chargement Power BI
CREATE INDEX idx_fact_ventes_date ON datamart.fact_ventes(date_id);
CREATE INDEX idx_fact_ventes_client ON datamart.fact_ventes(client_hash_id);
CREATE INDEX idx_fact_ventes_produit ON datamart.fact_ventes(produit_id);
```

#### Requête analytique 1 : Évolution du CA mensuel et croissance MoM (CTE + Window Function `LAG`)
```sql
WITH ventes_mensuelles AS (
    SELECT
        t.annee,
        t.mois,
        SUM(f.ca_net) AS ca_mensuel
    FROM datamart.fact_ventes f
    JOIN datamart.dim_temps t ON f.date_id = t.date_id
    GROUP BY t.annee, t.mois
)
SELECT
    annee,
    mois,
    ca_mensuel,
    LAG(ca_mensuel) OVER (ORDER BY annee, mois) AS ca_mois_precedent,
    ROUND(
        (ca_mensuel - LAG(ca_mensuel) OVER (ORDER BY annee, mois))
        / NULLIF(LAG(ca_mensuel) OVER (ORDER BY annee, mois), 0) * 100,
        2
    ) AS evolution_pct
FROM ventes_mensuelles
ORDER BY annee, mois;
```

#### Requête analytique 2 : Top 3 des produits les plus rentables par catégorie (`RANK`)
```sql
WITH classement_produits AS (
    SELECT
        p.categorie,
        p.nom_produit,
        SUM(f.marge_brute) AS marge_totale,
        RANK() OVER (PARTITION BY p.categorie ORDER BY SUM(f.marge_brute) DESC) AS rang
    FROM datamart.fact_ventes f
    JOIN datamart.dim_produit p ON f.produit_id = p.produit_id
    GROUP BY p.categorie, p.nom_produit
)
SELECT categorie, rang, nom_produit, marge_totale
FROM classement_produits
WHERE rang <= 3;
```

![image](https://hackmd.io/_uploads/HyP0YYS17e.png)


![image](https://hackmd.io/_uploads/BJmnrqrk7e.png)


---

## 5. Analyse avancée et prédiction du départ client en Python

Pour aller plus loin que de simples statistiques descriptives, un script Python connecté à PostgreSQL réalise deux analyses avancées.

### 5.1 Analyse exploratoire (EDA)
L'exploration des données avec `Pandas` et `Seaborn` permet de vérifier la distribution des ventes, d'identifier les pics saisonniers (ex. fin d'année) et de repérer les catégories de produits qui génèrent le plus de marge.

![image](https://hackmd.io/_uploads/HybSOjH1Ql.png)



### 5.2 Segmentation client RFM (Récence, Fréquence, Montant)
Chaque client reçoit une note de **1 à 5** sur trois critères simples :
* **Récence (R) :** Depuis combien de jours le client n'a-t-il pas commandé ? (Plus c'est récent, meilleure est la note).
* **Fréquence (F) :** Combien de commandes a-t-il passées au total ?
* **Montant (M) :** Combien d'argent a-t-il dépensé au total ?

En combinant ces notes, les clients sont classés en **5 groupes clairs** :
1. **Champions :** Achètent souvent, récemment et pour des montants élevés.
2. **Clients fidèles :** Achètent régulièrement avec un bon panier moyen.
3. **À fort potentiel :** Clients récents qu'il faut encourager à revenir.
4. **À risque :** Anciens bons clients qui n'ont plus commandé depuis longtemps.
5. **Perdus / Inactifs :** Clients n'ayant plus d'activité récente et faible fréquence.

### 5.3 Prédiction du départ client (Scoring de Churn)
Un client est considéré comme parti (*churn = 1*) s'il n'a passé aucune commande au cours des **90 derniers jours** malgré une ancienneté suffisante.

* **Méthode :** Entraînement d'un modèle de classification (**Random Forest** avec `Scikit-learn`) sur 80 % des clients, puis test de sa précision sur les 20 % restants.
* **Métrique privilégiée :** Le **Recall (Rappel)** et le **F1-Score**, car en commerce, il vaut mieux détecter un maximum de clients sur le point de partir (quitte à envoyer quelques offres promotionnelles en trop) plutôt que de les laisser partir sans réagir.
* **Résultat :** Le script calcule pour chaque client actif une probabilité de départ entre `0 %` et `100 %` et met à jour la table `datamart.dim_client` dans PostgreSQL.

```python
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import classification_report

# Variables explicatives : récence, fréquence, montant moyen, remise moyenne
X = df_rfm[["recence_jours", "frequence", "montant_total", "remise_moyenne"]]
y = df_rfm["is_churn"]

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42, stratify=y)

model = RandomForestClassifier(n_estimators=100, max_depth=6, random_state=42)
model.fit(X_train, y_train)

# Évaluation et calcul des probabilités pour tous les clients
print(classification_report(y_test, model.predict(X_test)))
df_rfm["proba_churn"] = model.predict_proba(X)[:, 1]
```

![image](https://hackmd.io/_uploads/SJ2xtiB1mx.png)


![image](https://hackmd.io/_uploads/H1l6YjrkQx.png)

---

## 6. Tableau de bord interactif sous Power BI

### 6.1 Modèle sémantique
Power BI Desktop est connecté directement à la base PostgreSQL (`datamart`). Les relations sont configurées en **étoile** : la table centrale `fact_ventes` est reliée aux 4 tables de dimensions par des relations **un-à-plusieurs (`1:*`)** à filtrage unique.

![image](https://hackmd.io/_uploads/Sy7luhBy7e.png)


### 6.2 Mesures DAX principales créées
Toutes les formules sont regroupées dans une table dédiée `_Mesures` pour garder le modèle propre :

```dax
// 1. Chiffre d'affaires total
CA Total = SUM(fact_ventes[ca_net])

// 2. Marge brute totale et taux de marge
Marge Brute = SUM(fact_ventes[marge_brute])
Taux de Marge % = DIVIDE([Marge Brute], [CA Total], 0)

// 3. Panier moyen par commande
Panier Moyen = DIVIDE([CA Total], DISTINCTCOUNT(fact_ventes[order_id]), 0)

// 4. Comparaison avec l'année précédente (Time Intelligence)
CA Année Précédente = CALCULATE([CA Total], SAMEPERIODLASTYEAR(dim_temps[date_complete]))
Croissance CA YoY % = DIVIDE([CA Total] - [CA Année Précédente], [CA Année Précédente], 0)

// 5. Chiffre d'affaires exposé au risque de départ (Probabilité de churn > 70 %)
CA à Risque =
CALCULATE(
    [CA Total],
    FILTER(dim_client, dim_client[proba_churn] >= 0.70)
)
```

### 6.3 Sécurité des données par rôle (Row-Level Security — RLS)
Afin que chaque responsable régional ne voie que les chiffres de sa propre zone géographique, des rôles RLS ont été configurés dans Power BI (*Modélisation → Gérer les rôles*) avec la règle `[region] = "Suisse Romande"` (ou la région concernée).

![image](https://hackmd.io/_uploads/rJ5zV6H1mx.png)


### 6.4 Organisation des 3 vues du tableau de bord

#### Page 1 : Vue Direction (Pilotage global)
* **Objectif :** Donner en 10 secondes une vision claire de la santé financière de l'entreprise.
* **Visuels :** 4 cartes KPI en haut (CA Total, Marge Brute, Panier Moyen, Croissance YoY %), courbe d'évolution mensuelle du CA comparée à l'année précédente, et répartition du chiffre d'affaires par région.

![image](https://hackmd.io/_uploads/rJK2maHkQx.png)


#### Page 2 : Vue Produits & Performance Commerciale
* **Objectif :** Identifier les produits moteurs et les produits peu rentables.
* **Visuels :** Graphique en barres des ventes par catégorie, analyse de Pareto (les 20 % de produits qui génèrent 80 % de la marge) et tableau détaillé avec mise en forme conditionnelle sur les taux de marge.

![image](https://hackmd.io/_uploads/SJYcPpH1Xe.png)


#### Page 3 : Vue Rétention & Prédiction Churn
* **Objectif :** Permettre à l'équipe marketing d'agir immédiatement pour retenir les clients menacés.
* **Visuels :** Répartition des clients par segment RFM, montant du **CA à Risque**, graphique des facteurs expliquant les départs, et liste interactive des clients à forte valeur ayant une probabilité de départ supérieure à 70 %.

![image](https://hackmd.io/_uploads/HkoiK6rkmg.png)


---

## 7. Vérification et fiabilité des chiffres

Avant de présenter le tableau de bord, chaque indicateur affiché dans Power BI a été comparé aux résultats calculés directement par requête SQL dans PostgreSQL afin de garantir **zéro erreur de calcul**.

| Indicateur testé | Résultat SQL (PostgreSQL) | Résultat Power BI (DAX) | Écart constaté |
| :--- | :--- | :--- | :--- |
| Nombre total de commandes | 27823 | 27823 | `0.00 %` |
| Chiffre d'affaires total (CHF) | 11410369.00 | 11410369.00 | `0.00 %` |
| Marge brute totale (CHF) | 4755514.30 | 4755514.30 | `0.00 %` |
| Nombre de clients actifs | 4489 | 4489 | `0.00 %` |

![image](https://hackmd.io/_uploads/BJlU9TB1me.png)
![image](https://hackmd.io/_uploads/BkbLuZ8k7g.png)


---

## 8. Résultats clés et recommandations pour l'entreprise

## 8. Résultats clés et recommandations pour l'entreprise

### 8.1 Principaux constats issus des données
1. **Performance financière et concentration des ventes :** L'entreprise dégage un chiffre d'affaires total de **11 410 369 CHF** pour une marge brute de **4 755 514 CHF** (soit un taux de marge de **41,68 %** et un panier moyen de **410,11 CHF**). Environ **51.2** du chiffre d'affaires est généré par seulement **20 %** des références produits (loi de Pareto), tandis que certaines références subissent des remises élevées qui pèsent sur la rentabilité.
2. **Poids régional et saisonnalité marquée :** La **Suisse Romande** représente le premier marché de l'entreprise (près de **5,0 M CHF**, soit ~44 % des ventes totales), devant la Suisse Alémanique et la France Voisine. L'activité atteint son pic au **printemps (mars à mai)** avant un net ralentissement en fin d'année (**novembre et décembre**).
3. **Risque d'attrition identifié :** Le modèle prédictif Random Forest a isolé **1497** clients présentant une probabilité de départ supérieure à **70 %**, représentant un chiffre d'affaires potentiel de **3 006 031.62 CHF** menacé à court terme.

### 8.2 Trois actions concrètes proposées à la direction
- **Action 1 — Campagne de rétention ciblée :** Contacter en priorité les **50 meilleurs clients** ayant une probabilité de départ supérieure à **70 %** (triés dans la *Vue Rétention & Churn*) avec une offre commerciale personnalisée. *Gain estimé : sauver 15 à 20 % de ce chiffre d'affaires à risque.*
- **Action 2 — Relance saisonnière d'automne et encadrement des remises :** Lancer une campagne promotionnelle ciblée dès le mois d'octobre pour compenser la baisse des ventes de novembre-décembre, tout en plafonnant les remises sur les produits à faible marge afin de préserver **+2 à 3 points** de marge brute.
- **Action 3 — Fidélisation des nouveaux clients :** Automatiser un e-mail de suivi 30 jours après le premier achat pour transformer les clients *« À fort potentiel »* en *« Clients fidèles »*.
