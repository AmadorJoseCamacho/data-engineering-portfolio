# Capa semántica y liquid clustering

Notebook: [capa_semantica_y_clustering.ipynb](notebooks/capa_semantica_y_clustering.ipynb)

## De qué se trata

Sobre el modelo estrella que armé en la [semana 03](../semana-03-modelado-gold), esta semana agregué una capa para quienes consumen los datos y probé cómo se optimiza una tabla grande. Tiene tres partes:

1. **APIs:** consumir una API REST desde un notebook.
2. **Capa semántica:** vistas que esconden los joins del modelo estrella.
3. **Optimización:** comparar una tabla con liquid clustering contra una sin optimizar.

## Módulo 1: APIs

Consulté DolarAPI con `requests` desde Databricks: la respuesta llegó con status 200 y 7 cotizaciones del dólar en Argentina (oficial, blue, bolsa, contado con liquidación, mayorista, cripto y tarjeta).

## Módulo 2: capa semántica

Creé el esquema `bootcamp.semantica`, separado de `gold`. En `gold` queda el modelo; en `semantica`, lo que consume el analista.

### Una columna que faltaba en el hecho

El ejercicio pedía exponer `ambientes`, y al buscarla en `information_schema` comprobé que no estaba en ninguna tabla de Gold: no la había incluido al construir `fact_propiedades`. En vez de reconstruir la tabla, hice lo que se hace con un hecho grande en producción: agregar la columna y rellenarla (backfill).

| Paso | Qué hice | Resultado |
|---|---|---|
| Verificar la llave | Recalculé `row_hash` (MD5 de `url` + `precio`) sobre Silver | 1.090.779 filas, 1.090.779 hashes únicos |
| Verificar el cruce | Uní Silver con Gold por ese hash | 1.090.779 coincidencias |
| Agregar la columna | `alter table ... add column ambientes int` | Columna creada, vacía |
| Rellenarla | `merge` por `row_hash`, solo `when matched` | 1.090.779 filas actualizadas, 0 insertadas |
| Validar | Comparar Silver y Gold con `<=>` | 1.090.779 filas iguales |

### Vistas para el consumidor

- **`v_propiedades_venta_usd`:** une el hecho con `dim_zona` y `dim_tipo_operacion`, filtra por moneda USD y expone partido, región, precio, precio por m², metros cuadrados y ambientes.
- **`v_comparativa_zona`:** por partido, la cantidad de avisos, el precio mínimo, máximo y promedio, el precio por m² promedio y los ambientes promedio.

## Módulo 3: liquid clustering

Para que la diferencia se pudiera medir, multipliqué por 200 las 1,09 M de filas del hecho con un `cross join` y creé dos tablas iguales: `fp_sin_optimizar` y `fp_con_clustering`, esta última con `cluster by (fecha_id, tipo_operacion_id, zona_id)`.

Medí la misma consulta en las dos con PySpark: un filtro por rango de fechas y tipo de operación, agrupado por zona. Hice una ejecución de calentamiento que no cuenta y después 5 mediciones con `time.perf_counter()`.

| Tabla | Tiempos (s) | Mediana |
|---|---|---|
| `fp_sin_optimizar` | 0,89 · 0,99 · 0,97 · 0,85 · 0,87 | 0,89 s |
| `fp_con_clustering` | 0,70 · 0,69 · 0,71 · 0,69 · 0,70 | 0,70 s |

La tabla con clustering respondió un 21 % más rápido, y con tiempos más estables entre ejecuciones.

## Lo que aprendí

- **Vista o tabla:** de Bronze a Gold guardo tablas, porque cada capa hace trabajo caro o conserva historia. En la capa semántica uso vistas, porque solo reorganizan datos que ya existen: no copian nada, no necesitan un proceso de carga y siempre muestran lo último de Gold.
- **Backfill en vez de reconstruir:** en un hecho grande, o cuando la fuente no tiene toda la historia, se agrega la columna con `alter table` y se rellena con `merge`. Reconstruir solo es seguro si la fuente tiene todo.
- **Replicar el hash exactamente igual:** para usar `row_hash` como llave del merge, la expresión tiene que ser idéntica a la que generó la tabla, sobre las mismas columnas de origen. Si no, el merge no encuentra coincidencias y no da error.
- **`=` no sirve para validar con nulos:** `null = null` no da verdadero. Para comparar valores que pueden ser nulos hay que usar `<=>`.
- **Liquid clustering:** ordena los datos dentro de los archivos según las columnas por las que más se filtra, para que una consulta pueda saltarse los archivos que no le sirven. A diferencia del particionado, se puede cambiar de columnas sin reescribir la tabla.
- **Medir bien en serverless:** no se puede desactivar la caché, así que calenté las dos tablas antes de medir, para que compitieran en las mismas condiciones.

Los enunciados de los ejercicios son del curso; las soluciones y las respuestas son mías, desarrolladas con ayuda de IA.
