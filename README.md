# TP — Base de données fédérée (MySQL + PostgreSQL)

## Contexte
Une entreprise dispose de deux systèmes indépendants :

- **Gestion de stock** (MySQL) : catalogue produits et niveaux de stock
- **Plateforme e-commerce** (PostgreSQL) : clients, commandes et détails des ventes

Le directeur veut savoir quels produits se vendent le plus et quel est leur stock restant. Cette information est répartie sur deux SGBD différents. L'objectif du TP est de mettre en place un **système fédéré** permettant d'interroger les deux bases en une seule requête.

---

## Prérequis

- Docker Desktop installé et démarré

---

## Partie 1 — Création du projet

### Structure des dossiers

Créer la structure suivante :

```bash
mkdir -p db_federee/data
cd db_federee
```

```
db_federee/
├── docker-compose.yml
├── Dockerfile
├── data/
│   ├── produits_stock.csv
│   ├── stocks.csv
│   ├── produits_ecom.csv
│   ├── clients.csv
│   ├── commandes.csv
│   └── details_commande.csv
└── README.md
```

Télécharger les fichiers CSV suivants et les placer dans le dossier `data/` :

| Fichier | Téléchargement |
|---------|----------------|
| `produits_stock.csv` | [Télécharger](https://drive.google.com/file/d/1q5OjwJTjKZ2gReTbu2efC596eHpAPZ0C/view?usp=sharing) |
| `stocks.csv` | [Télécharger](https://drive.google.com/file/d/1oXQJnKjK6-kX0ImqAOBytNBwdoL6rs2X/view?usp=sharing) |
| `produits_ecom.csv` | [Télécharger](https://drive.google.com/file/d/10c6miZasgj12UBtcouzNyE9xPkwI0tnx/view?usp=sharing) |
| `clients.csv` | [Télécharger](https://drive.google.com/file/d/1xogn9YXSVZDIoDa43Cmxbxlc7Ng9D7AA/view?usp=sharing) |
| `commandes.csv` | [Télécharger](https://drive.google.com/file/d/1dKfnB94m-KHyqESHIjjFLwwc35IoAtBp/view?usp=sharing) |
| `details_commande.csv` | [Télécharger](https://drive.google.com/file/d/1BohJKk6Yqe2a6RP12iyUSAzSuoEaIdSX/view?usp=sharing) |

### Dockerfile

Le conteneur PostgreSQL nécessite l'extension `mysql_fdw` qui n'est pas incluse dans l'image officielle. Créer un `Dockerfile` personnalisé pour construire l'image:

```dockerfile
FROM postgres:15

RUN apt-get update && apt-get install -y \
    postgresql-15-mysql-fdw \
    && rm -rf /var/lib/apt/lists/*
```

### docker-compose.yml

Créer le fichier `docker-compose.yml` qui orchestre les deux conteneurs :

```yaml
services:

  mysql_db:
    image: mysql:8.0
    container_name: mysql_container
    environment:
      MYSQL_ROOT_PASSWORD: root123
      MYSQL_DATABASE: stock_db
    ports:
      - "3307:3306"
    volumes:
      - ./data:/var/lib/mysql-files
    networks:
      - fdw_network

  postgres_db:
    build: .
    container_name: postgres_container
    environment:
      POSTGRES_PASSWORD: pg123
      POSTGRES_DB: ecom_db
    ports:
      - "5433:5432"
    volumes:
      - ./data:/data
    networks:
      - fdw_network

networks:
  fdw_network:
    driver: bridge
```

> Les deux conteneurs sont sur le même réseau Docker `fdw_network` : ils se voient par leur nom de service (`mysql_db`, `postgres_db`). Le dossier `data/` est monté dans les deux conteneurs — les CSV seront accessibles à `/data/` sans copie manuelle.

---

## Partie 2 — Démarrage des conteneurs

Ouvrir un terminal dans le dossier `db_federee/` et lancer :

```bash
docker-compose up -d --build
```

Vérifier que les deux conteneurs tournent :

```bash
docker ps
```


> **Note** : le dossier `data/` est automatiquement monté dans les deux conteneurs via un volume Docker. Les fichiers CSV sont donc accessibles directement à `/data/` à l'intérieur des conteneurs, sans aucune copie manuelle.

---

## Partie 3 — Gestion de stock (MySQL)

### Connexion

```bash
docker exec -it mysql_container mysql -u root -proot123 stock_db
```

### Création des tables

```sql
CREATE TABLE produits (
    produit_id   INT            NOT NULL PRIMARY KEY,
    nom_produit  VARCHAR(150)   NOT NULL,
    categorie    VARCHAR(50)    NOT NULL,
    prix_achat   DECIMAL(10,2)  NOT NULL,
    ean          CHAR(13)       NOT NULL UNIQUE
);

CREATE TABLE stocks (
    produit_id      INT  NOT NULL PRIMARY KEY,
    quantite_dispo  INT  NOT NULL,
    seuil_alerte    INT  NOT NULL,
    FOREIGN KEY (produit_id) REFERENCES produits(produit_id)
);
```

### Chargement des données

```sql
LOAD DATA INFILE '/var/lib/mysql-files/produits_stock.csv'
INTO TABLE produits
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;

LOAD DATA INFILE '/var/lib/mysql-files/stocks.csv'
INTO TABLE stocks
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;
```

### Vérification

```sql
SELECT p.produit_id, p.nom_produit, p.ean, s.quantite_dispo, s.seuil_alerte
FROM produits p
JOIN stocks s ON p.produit_id = s.produit_id
LIMIT 10;
```

---

## Partie 4 — Plateforme e-commerce (PostgreSQL)

### Connexion

Ouvrir un **nouveau terminal** :

```bash
docker exec -it postgres_container psql -U postgres ecom_db
```

### Création des tables

```sql
CREATE TABLE produits (
    id           INT            PRIMARY KEY,
    nom_produit  VARCHAR(150)   NOT NULL,
    categorie    VARCHAR(50)    NOT NULL,
    prix_vente   DECIMAL(10,2)  NOT NULL,
    ean          CHAR(13)       NOT NULL UNIQUE
);

CREATE TABLE clients (
    id_client        INT          PRIMARY KEY,
    nom              VARCHAR(100) NOT NULL,
    prenom           VARCHAR(100) NOT NULL,
    pays             VARCHAR(100) NOT NULL,
    date_inscription DATE         NOT NULL
);

CREATE TABLE commandes (
    commande_id    INT         PRIMARY KEY,
    client_id      INT         NOT NULL REFERENCES clients(id_client),
    date_commande  TIMESTAMP   NOT NULL,
    statut         VARCHAR(20) NOT NULL
);

CREATE TABLE details_commande (
    detail_id     INT            PRIMARY KEY,
    commande_id   INT            NOT NULL REFERENCES commandes(commande_id),
    produit_id    INT            NOT NULL REFERENCES produits(id),
    quantite      INT            NOT NULL,
    prix_unitaire DECIMAL(10,2)  NOT NULL
);
```

### Chargement des données

```sql
COPY produits FROM '/data/produits_ecom.csv' WITH (FORMAT csv, HEADER true);

COPY clients FROM '/data/clients.csv' WITH (FORMAT csv, HEADER true);

COPY commandes FROM '/data/commandes.csv' WITH (FORMAT csv, HEADER true);

COPY details_commande FROM '/data/details_commande.csv' WITH (FORMAT csv, HEADER true);
```

### Vérification

```sql
SELECT
    (SELECT COUNT(*) FROM produits)          AS nb_produits,
    (SELECT COUNT(*) FROM clients)           AS nb_clients,
    (SELECT COUNT(*) FROM commandes)         AS nb_commandes,
    (SELECT COUNT(*) FROM details_commande)  AS nb_details;
```

---

## Partie 5 — Le problème

On veut répondre à cette question depuis PostgreSQL :

> *Quels produits se vendent le plus, et quel est leur stock restant ?*

```sql
SELECT p.nom_produit, SUM(d.quantite) AS total_vendu, s.quantite_dispo
FROM details_commande d
JOIN produits p ON d.produit_id = p.id
JOIN stocks s ON p.ean = s.ean
GROUP BY p.nom_produit
ORDER BY total_vendu DESC;
```

**Résultat** : `ERROR: relation "stocks" does not exist`

La table `stocks` est dans MySQL. PostgreSQL ne peut pas y accéder directement.

---

## Partie 6 — Mise en place du FDW

> Toutes les commandes de cette partie s'exécutent dans **PostgreSQL** uniquement.


> Connexion si ce n'est pas déjà fait :
> ```bash
> docker exec -it postgres_container psql -U postgres ecom_db
> ```

### 6.1 — Activer l'extension

```sql
CREATE EXTENSION IF NOT EXISTS mysql_fdw;
```

### 6.2 — Déclarer le serveur MySQL distant

```sql
CREATE SERVER serveur_stock
    FOREIGN DATA WRAPPER mysql_fdw
    OPTIONS (host 'mysql_db', port '3306');
```

### 6.3 — Créer le mapping utilisateur

```sql
CREATE USER MAPPING FOR postgres
    SERVER serveur_stock
    OPTIONS (username 'root', password 'root123');
```

### 6.4 — Créer les foreign tables

```sql
CREATE FOREIGN TABLE produits_stock (
    produit_id   INT,
    nom_produit  VARCHAR(150),
    categorie    VARCHAR(50),
    prix_achat   DECIMAL(10,2),
    ean          CHAR(13)
)
SERVER serveur_stock
OPTIONS (dbname 'stock_db', table_name 'produits');

CREATE FOREIGN TABLE niveaux_stock (
    produit_id      INT,
    quantite_dispo  INT,
    seuil_alerte    INT
)
SERVER serveur_stock
OPTIONS (dbname 'stock_db', table_name 'stocks');
```

### 6.5 — Vérification

```sql
-- Lister les foreign tables
\dE

-- Lire les données MySQL depuis PostgreSQL
SELECT * FROM produits_stock LIMIT 5;
SELECT * FROM niveaux_stock LIMIT 5;
```

---

## Partie 7 — Requêtes fédérées

### Requête 1 — Ventes par produit avec stock restant

```sql
SELECT
    p.nom_produit               AS "Produit",
    p.categorie                 AS "Catégorie",
    SUM(d.quantite)             AS "Total vendu",
    MAX(ns.quantite_dispo)      AS "Stock restant"
FROM details_commande d
JOIN produits p         ON d.produit_id = p.id
JOIN produits_stock ps  ON p.ean = ps.ean
JOIN niveaux_stock ns   ON ps.produit_id = ns.produit_id
GROUP BY p.nom_produit, p.categorie
ORDER BY SUM(d.quantite) DESC
LIMIT 20;
```

### Requête 2 — Produits sous le seuil d'alerte

```sql
SELECT
    p.nom_produit               AS "Produit",
    MAX(ns.quantite_dispo)      AS "Stock restant",
    MAX(ns.seuil_alerte)        AS "Seuil d'alerte",
    SUM(d.quantite)             AS "Ventes totales"
FROM details_commande d
JOIN produits p         ON d.produit_id = p.id
JOIN produits_stock ps  ON p.ean = ps.ean
JOIN niveaux_stock ns   ON ps.produit_id = ns.produit_id
WHERE ns.quantite_dispo < ns.seuil_alerte
GROUP BY p.nom_produit
ORDER BY MAX(ns.quantite_dispo) ASC;
```

### Requête 3 — Chiffre d'affaires et marge par catégorie

```sql
SELECT
    p.categorie                                             AS "Catégorie",
    SUM(d.quantite * d.prix_unitaire)                      AS "CA (FCFA)",
    SUM(d.quantite * ps.prix_achat)                        AS "Coût (FCFA)",
    SUM(d.quantite * (d.prix_unitaire - ps.prix_achat))    AS "Marge (FCFA)"
FROM details_commande d
JOIN produits p         ON d.produit_id = p.id
JOIN produits_stock ps  ON p.ean = ps.ean
GROUP BY p.categorie
ORDER BY SUM(d.quantite * d.prix_unitaire) DESC;
```

---

## Arrêt

```bash
# Arrêter les conteneurs
docker-compose down

# Arrêter et supprimer les données (repartir de zéro)
docker-compose down -v
```
