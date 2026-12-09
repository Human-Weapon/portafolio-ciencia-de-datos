# Seguimiento de mantenimiento de pozos

**Práctica académica · SQL y SQLite**

## Propósito

Construí una base relacional para consultar órdenes por pozo, distinguir pendientes vencidos y detectar pozos sin actividad registrada. El ejercicio muestra cómo cambia una consulta cuando el reporte debe conservar los pozos sin órdenes.

## Datos y técnicas

Cinco pozos y nueve órdenes ficticias, distribuidas en [dos CSV sintéticos](data/README.md). La clave del pozo relaciona ambas tablas en una relación de uno a muchos. El notebook incluye el diccionario completo y comprueba que SQLite rechaza una orden con una clave foránea inexistente.

Usé `INNER JOIN` y `LEFT JOIN`, `CASE WHEN` con fecha de corte, y tres subconsultas con `EXISTS`, `NOT EXISTS` y `AVG` correlacionado.

## Resultados

El cruce interno devolvió nueve órdenes. El izquierdo devolvió diez filas porque conservó a P05 con valores `NULL` en las columnas de órdenes. Al 1 de marzo de 2026 había cinco órdenes cerradas, una abierta vencida y tres abiertas en plazo. `EXISTS` identificó dos pozos con correctivas abiertas y `NOT EXISTS` identificó un pozo sin órdenes.

![Ejemplo de INNER JOIN y LEFT JOIN](resultados/cruces-sql.png)

## Reproducción

Abre el [notebook](codigo/analisis.ipynb) desde esta carpeta o desde `codigo/`, con Python 3.11 o posterior. Ejecuta todas las celdas. La biblioteca estándar carga los CSV y crea SQLite en memoria.
