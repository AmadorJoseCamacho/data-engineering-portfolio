# 👋 Data Engineering Portfolio: Amador Camacho

Portafolio de proyectos de **ingeniería de datos**: ingesta, modelado y calidad de datos en arquitecturas *lakehouse*.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-amador--camacho-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amador-camacho/)

## 🧰 Stack

![Databricks](https://img.shields.io/badge/Databricks-FF3621?logo=databricks&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?logo=apachespark&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?logo=databricks&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-00ADD4?logo=delta&logoColor=white)
![Unity Catalog](https://img.shields.io/badge/Unity%20Catalog-1B3139)

## 📂 Proyectos

| Proyecto | Descripción | Tecnologías |
|---|---|---|
| [EDA de avisos inmobiliarios: capa Bronze](bootcamp-data-engineering/semana-01-eda-propiedades) | Ingesta de 1,2 M de avisos en arquitectura medallion y diagnóstico de calidad de datos: nulos, centinelas, duplicados y outliers | Databricks, Spark SQL, Unity Catalog, Delta Lake |
| [Arquitectura medallion: de Bronze a Silver](bootcamp-data-engineering/semana-02-medallion-silver) | Capa Silver de 1,09 M de avisos únicos: tipado, normalización con tabla de referencia, deduplicación, flags de calidad y validaciones automáticas | Databricks, Spark SQL, Delta Lake |
| [Modelado Gold y cargas incrementales](bootcamp-data-engineering/semana-03-modelado-gold) | Modelo estrella sobre 1,09 M de avisos (5 dimensiones y tabla de hechos) y cargas incrementales con `insert into`, `insert overwrite` y `merge`: upsert, deduplicación con hash y soft delete | Databricks, Spark SQL, Delta Lake |
| [Python y PySpark sobre la capa Silver](bootcamp-data-engineering/semana-05-python-pyspark) | DataFrame API y lectura de planes de ejecución: lazy evaluation, Catalyst, column pruning, predicate pushdown y shuffle; la misma consulta en API, `spark.sql()` y SQL | Databricks, PySpark, Photon |
| [Capa semántica y liquid clustering](bootcamp-data-engineering/semana-06-capa-semantica) | Vistas de consumo sobre el modelo estrella, backfill de una columna en un hecho de 1,09 M de filas con `merge` por hash, y liquid clustering medido sobre 200 veces ese volumen | Databricks, Spark SQL, PySpark, Delta Lake |

➡️ Todos los proyectos del bootcamp en **[bootcamp-data-engineering](bootcamp-data-engineering)**.

## 📫 Contacto

- LinkedIn: [linkedin.com/in/amador-camacho](https://www.linkedin.com/in/amador-camacho/)
