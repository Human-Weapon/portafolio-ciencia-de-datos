# Temperatura media anual en Nueva York

**Práctica académica · Series de tiempo**

## Propósito

Pronostiqué 16 años de temperatura media desde un solo corte temporal y comparé el resultado con dos referencias simples.

## Datos y técnicas

La serie anual cubre 1870–2020. Ajusté con los primeros 135 años y reservé 2005–2020 para prueba. La prueba ADF con tendencia apoyó un ajuste en niveles con tendencia determinista. Los ocho modelos se entrenaron con `d=0`, se compararon por AIC y se comprobó la convergencia. Después revisé los residuos con Ljung–Box y Jarque–Bera.

Los datos de terceros se obtienen desde la [fuente del curso](https://github.com/JoseRaulCastro/EBAC/blob/main/TempNY.csv). En [Datos](data/README.md) están el enlace de descarga y el hash del archivo que reproduce el análisis.

## Resultados

El menor AIC fue **425.72** para **ARIMA(0,0,0) con tendencia lineal**. En prueba logró **MAE = 0.8046** y **RMSE = 0.9484**, frente a RMSE de 1.7947 al repetir el último valor y 1.7437 para la deriva ingenua. Los intervalos puntuales al 95 % incluyeron las 16 observaciones reservadas. La cobertura corresponde a un solo origen de pronóstico y 16 años.

![Pronóstico y observaciones reservadas](resultados/pronostico.png)

## Reproducción

Descarga el archivo con el nombre indicado en [Datos](data/README.md). Instala las [dependencias verificadas](requirements.txt) en Python 3.13. Abre el [notebook](codigo/analisis.ipynb) desde esta carpeta o desde `codigo/` y ejecuta todas las celdas.
