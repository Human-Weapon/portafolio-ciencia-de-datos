# Precios de vivienda

**Práctica académica · Regresión lineal y selección de variables**

## Propósito

Evalué si la selección por avance, eliminación hacia atrás y búsqueda bidireccional llega al mismo conjunto de predictores del precio de venta.

## Datos y técnicas

Utilicé 21,613 ventas correspondientes a 21,436 viviendas de la base de King County empleada en EBAC. Reservé el 20 % de los identificadores de vivienda con semilla 42 para evitar que ventas de la misma vivienda aparecieran en ambos conjuntos. La selección se hizo solo en entrenamiento, con contrastes F parciales y umbral de 0.05. Ajusté mínimos cuadrados matriciales y cotejé coeficientes y predicciones con statsmodels.

Los datos de terceros se obtienen desde la [fuente del curso](https://github.com/JoseRaulCastro/EBAC/blob/main/kc_house_data.csv). En [Datos](data/README.md) están el enlace de descarga y el hash del archivo que reproduce el análisis.

## Resultados

Las tres rutas conservaron el mismo conjunto de 15 predictores. En 4,324 ventas reservadas, las tres obtuvieron **R² = 0.69315**, **MAE = 127,678 USD** y **RMSE = 207,023 USD**. La prueba mide desempeño dentro de esta muestra. La inferencia después de buscar variables es exploratoria.

![Comparación de los tres métodos en prueba](resultados/evaluacion.png)

## Reproducción

Descarga el archivo con el nombre indicado en [Datos](data/README.md). Instala las [dependencias verificadas](requirements.txt) en Python 3.13. Abre el [notebook](codigo/analisis.ipynb) desde esta carpeta o desde `codigo/` y ejecuta todas las celdas.
