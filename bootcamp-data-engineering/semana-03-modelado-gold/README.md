# Modelado Gold y cargas incrementales

Notebook: [modelado_gold_y_merge.ipynb](notebooks/modelado_gold_y_merge.ipynb)

## De qué se trata

Con la capa Silver lista ([semana 02](../semana-02-medallion-silver), 1,09 M de avisos), esta semana armé la capa Gold como modelo estrella. Después practiqué las distintas formas de cargar datos en una tabla Delta: `insert into`, `insert overwrite` y `merge`.

## Módulo 1: modelo estrella

```
                 dim_zona
                     |
dim_tipo_operacion — fact_propiedades — dim_fecha
                     |
        dim_caracteristicas   dim_orientacion
```

| Tabla | Filas | Llave |
|---|---|---|
| `dim_zona` | 36 | `zona_id` (identity) |
| `dim_tipo_operacion` | 15 | `tipo_operacion_id` (identity) |
| `dim_fecha` | 4.018 | `fecha_id` (`yyyyMMdd`) |
| `dim_caracteristicas` | 18 | `caracteristicas_id` (identity) |
| `dim_orientacion` | 9 | `orientacion_id` (identity) |
| `fact_propiedades` | 1.090.779 | `row_hash` (MD5 de `url` + `precio`) |

Decisiones:
- **`dim_zona` tiene una fila por partido y región.** La ciudad se deriva de la región: 'capital federal' es CABA y el resto, GBA.
- **`dim_fecha` se genera, no se arma con los datos.** Al revisar las fechas encontré un hueco de 3 días sin avisos (entre el 2025-12-06 y el 2025-12-10). Con `sequence` el calendario cubre 2020 a 2030 sin huecos, y `fecha_id` como `yyyyMMdd` no cambia si se reconstruye la tabla. La semana empieza el lunes.
- **Los nulos no se pierden.** Los avisos sin tipo de operación, moneda, estado u orientación quedan como 'sin especificar'. Así, las 1.090.779 filas de la tabla de hechos encuentran su dimensión: ninguna llave quedó en `null`.
- **`dim_caracteristicas` es una *junk dimension*:** junta estado y cochera, dos atributos chicos que no justifican una dimensión cada uno.

## Módulo 2: cargas incrementales

| Ejercicio | Qué probé | Resultado |
|---|---|---|
| `insert into` | Dos cargas seguidas (alquileres y ventas) | La tabla acumula: 500 + 500 |
| `insert into` + `not exists` | Correr dos veces la misma carga | 13.561 filas la primera vez, 0 la segunda |
| `insert overwrite` | Dos cargas seguidas | Solo quedan las 500 de la segunda |
| `merge` solo insert | 100 filas existentes + 100 nuevas | 100 insertadas, 0 actualizadas |
| `merge` upsert | Las mismas 100 filas con el precio +10 % | 100 actualizadas, 0 insertadas |
| `merge` con hash | 200 filas repetidas + 200 nuevas | 200 insertadas; 400 filas y 400 hashes |
| `merge` con soft delete | Lote que trae 100 de las 200 filas | 100 activas y 100 marcadas como borradas |

## Lo que aprendí

- **La llave del `merge` identifica la fila, no su valor.** Si el precio forma parte del `on` y el precio es justo lo que cambia, ninguna fila coincide y el `merge` inserta duplicados en lugar de actualizar.
- **Probar la idempotencia es correr dos veces lo mismo.** Con `limit` sin `order by`, cada ejecución trae otras filas y la prueba no demuestra nada.
- **`=` no sirve para comparar nulos.** `null = null` no es verdadero, así que un aviso sin precio nunca se reconoce como existente. Con `<=>` sí.
- **El orden de un `case` importa.** Al clasificar orientaciones, `like '%este%'` evaluado antes que `'%oeste%'` dejaba 'oeste' como 'este'.
- **Un soft delete se detecta en la fuente.** Con `when not matched by source`, lo que deja de venir en el lote se marca como borrado sin perder la fila.
- **`create or replace` en vez de `drop` + `create`:** es atómico y conserva el historial de la tabla.

Los enunciados de los ejercicios son del curso; las soluciones y las respuestas son mías, desarrolladas con ayuda de IA.
