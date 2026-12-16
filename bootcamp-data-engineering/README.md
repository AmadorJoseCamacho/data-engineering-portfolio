# 🎓 Bootcamp de Data Engineering

Proyectos prácticos desarrollados durante un bootcamp intensivo de **11 semanas** de ingeniería de datos. La primera semana es introductoria; desde la segunda, cada semana se construye un proyecto sobre **Databricks** con datos reales, numerados del 01 al 10.

## 📚 Proyectos

| Semana | Proyecto | Qué se trabajó | Estado |
|---|---|---|---|
| 01 | [EDA de avisos inmobiliarios: capa Bronze](semana-01-eda-propiedades) | Ingesta con Unity Catalog y Volumes, EDA y calidad de datos con CTEs y window functions | ✅ |
| 02 | [Arquitectura medallion: de Bronze a Silver](semana-02-medallion-silver) | Perfilado estadístico, tabla de referencia, tipado, deduplicación con window functions, flags de calidad y validaciones | ✅ |
| 03 | [Modelado Gold y cargas incrementales](semana-03-modelado-gold) | Modelo estrella (dimensiones, tabla de hechos, calendario generado), `insert into`, `insert overwrite`, hash con MD5 y `merge` (upsert, deduplicación y soft delete) | ✅ |
| 04 | Próximamente | | 🔜 |
| 05 | [Python y PySpark sobre la capa Silver](semana-05-python-pyspark) | Python base, DataFrame API, lazy evaluation, lectura de planes con `explain()` (Catalyst, column pruning, predicate pushdown, shuffle) y comparación API / `spark.sql()` / SQL | ✅ |
| 06 | [Capa semántica y liquid clustering](semana-06-capa-semantica) | Consumo de APIs, capa semántica con vistas, backfill de una columna con `alter table` + `merge`, y comparación de tiempos con y sin liquid clustering | ✅ |
| 07 | Próximamente | | 🔜 |
| 08 | Próximamente | | 🔜 |
| 09 | Próximamente | | 🔜 |
| 10 | Próximamente | | 🔜 |

## 🧰 Stack

Databricks · Spark SQL · PySpark · Delta Lake · Unity Catalog

## 📂 Organización

Cada carpeta `semana-XX-<tema>/` contiene:
- `README.md`: contexto, arquitectura, hallazgos y decisiones del proyecto.
- `notebooks/`: notebooks de Databricks exportados con sus resultados.
