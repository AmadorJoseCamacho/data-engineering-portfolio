# Python y PySpark sobre la capa Silver

Notebooks:
- [python_para_spark.ipynb](notebooks/python_para_spark.ipynb): de Python básico a Spark.
- [narrow_transformations.ipynb](notebooks/narrow_transformations.ipynb): transformaciones narrow y lectura de planes de ejecución.

## De qué se trata

Hasta la semana anterior trabajé solo con SQL. Esta semana pasé a PySpark, usando como datos la tabla `bootcamp.silver.propiedades` que construí en la [semana 02](../semana-02-medallion-silver) (1,09 M de avisos).

Más que aprender la sintaxis, me interesaba entender qué hace Spark por dentro con lo que le escribo. Por eso en cada ejercicio leí el plan de ejecución con `explain()`.

## Lo que practiqué

- **Python base:** tipos, f-strings con formato (ancho, alineación, separador de miles), listas, sets, diccionarios, funciones y `enumerate`.
- **DataFrame API:** `select`, `drop`, `withColumnRenamed`, `filter`, `withColumn` con `when`, `groupBy().agg()`, `orderBy` y `limit`.
- **La misma consulta de tres formas:** DataFrame API, `spark.sql()` y `%sql`.

## Lo que muestran los planes

- **Lazy evaluation:** encadenar filtros y `select` no ejecuta nada. La lectura ocurre recién con una acción (`show`, `count`, `display`).
- **Catalyst fusiona filtros:** tres `.filter()` aparecen como tres `Filter` en el plan *Parsed*, y como uno solo con `AND` en el *Optimized*. Catalyst además agrega `isnotnull` por cada columna filtrada.
- **Column pruning:** el scan lee solo las columnas que se usan. En el pipeline de ventas en USD de más de 100 m², lee 7 de 33 columnas.
- **Predicate pushdown:** los filtros quedan dentro del scan (`DataFilters`), así que no hay un paso `Filter` aparte en el plan físico.
- **Narrow vs wide:** filtrar y seleccionar no generan shuffle. Un `group by` sí (`hashpartitioning(partido)`), y con eso el job se divide en stages. El mismo `group by` con `order by` agrega un segundo shuffle.
- **`limit` cambia el plan:** con `orderBy` + `limit(20)`, Spark usa `TopK`. Cada partición se queda con sus 20 mejores filas, y solo esas viajan a una partición final.

## La misma consulta, tres formas

Escribí el conteo y el precio promedio de ventas en USD por partido con la DataFrame API, con `spark.sql()` y con `%sql`. Las tres devuelven la misma tabla: `exceptAll` da 0 en los dos sentidos, y los tres planes físicos tienen los mismos pasos. Lo mismo pasa con el top 20 de alquileres en pesos.

Lo que más me enseñó fue un error mío. En la primera versión, una de las tres consultas tenía `round` y las otras no. Los planes eran iguales en estructura, pero los resultados diferían en los decimales. Catalyst garantiza el mismo plan para la misma consulta, no para consultas parecidas.

## Otras cosas que aprendí

- **Serverless no expone `SparkContext`:** usa Spark Connect, así que `spark.sparkContext.defaultParallelism` da error y no se puede ver la cantidad de cores.
- **Un loop de Python con `spark.sql()` lee la tabla una vez por iteración.** Para contar avisos por partido, un `group by` da el mismo resultado en una sola lectura. El loop tiene sentido para recorrer tablas, columnas o fechas, no filas.
- **Las acciones intermedias son lecturas de más:** cada `count()` vuelve a ejecutar el plan desde la tabla.
- **Los datos siguen trayendo sorpresas:** el top de alquileres en pesos lo encabeza un aviso de $1.200.000.000 al mes. Para analizar precios hay que usar la columna `apto_analisis_precio` que dejé en Silver.

Los enunciados de los ejercicios son del curso; las soluciones y las respuestas son mías, desarrolladas con ayuda de IA.
