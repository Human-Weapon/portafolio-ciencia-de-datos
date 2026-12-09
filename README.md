# Portafolio de ciencia de datos

Cuatro casos académicos de EBAC sobre consultas operativas, regresión, pronóstico y visualización. Cada proyecto incluye un cuaderno ejecutado, una vista de resultados y pasos para repetir el análisis.

| Proyecto | Análisis | Resultado |
| --- | --- | --- |
| [Mantenimiento de pozos](01-mantenimiento-de-pozos/README.md) | Modelo relacional de pozos y órdenes con controles de integridad en SQLite. | La unión izquierda conservó un pozo que todavía no tenía órdenes. |
| [Precios de vivienda](02-precio-de-viviendas/README.md) | Tres métodos de selección de variables con una prueba separada por vivienda. | Los tres conservaron 15 variables y obtuvieron un R² de 0.6932 en prueba. |
| [Temperatura en Nueva York](03-temperatura-nueva-york/README.md) | Comparación de ocho modelos ARIMA con un conjunto de prueba posterior al entrenamiento. | El RMSE fue 0.9484 frente a 1.7947 al repetir el último valor observado. |
| [Producción de crudo en México y Brasil](04-produccion-de-crudo/README.md) | Comparación de las series anuales de UNData. | Brasil rebasó a México en 2016 y la brecha llegó a 79.938 Mt en 2024. |

## Alcance

Mantenimiento emplea datos sintéticos creados para la práctica. Vivienda y temperatura usan conjuntos de referencia de los cursos. El caso de crudo utiliza datos de UNData. Sus fuentes se enlazan en cada proyecto y los archivos externos se descargan por separado. Los resultados describen ejercicios académicos.

Para consultar una solución, abre el notebook o la vista de resultados desde el README del caso. Para reproducirla, sigue las instrucciones de su carpeta.
