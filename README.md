# Projet 7 — Prévision de consommation énergétique (HDFS & Hive)

## Architecture et flux de données
- **HDFS (`/data/energie/raw`)** : stockage du fichier brut (`household_power_consumption.txt`).
- **Hive External Table (`energie_db.conso_brute_ext`)** : lecture du fichier brut (`TEXTFILE`, séparateur `;`, `skip.header.line.count="1"`) sans couplage destructif avec le stockage HDFS.
- **Hive Partitioned ORC Table (`energie_db.conso_horaire_orc`)** : stockage optimisé en **ORC** et partitionné dynamiquement par `(annee, mois)` avec agrégation horaire.

## Reproduction
1. Démarrer les services HDFS et YARN (`start-dfs.sh`, `start-yarn.sh`) et vérifier `jps`.
2. Exécuter `./hdfs_ingest.sh`.
3. Lancer `hive -f hive_pipeline.sql` (avec `JAVA_HOME` pointant vers Java 8 si nécessaire).
# projet7_Big_Data
