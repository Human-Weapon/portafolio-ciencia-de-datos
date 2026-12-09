# Producción de crudo convencional en México y Brasil

**Práctica académica · Visualización de series de energía**

## Propósito

Comparé la producción anual de crudo convencional en México y Brasil para ubicar el máximo mexicano, el primer año en que Brasil lo superó y la diferencia al cierre de la serie.

## Datos y técnicas

Trabajé con 70 observaciones de 1990 a 2024, una por país y por año. Filtré la exportación de la División de Estadística de las Naciones Unidas, verifiqué años y unidades, y convertí los miles de toneladas a millones de toneladas (Mt). Calculé el cambio respecto a 2004, el máximo mexicano de la serie, y preparé una gráfica de líneas anotada y una comparación de los cambios absolutos. [UNData · Energy Statistics Database](https://data.un.org/Data.aspx?d=EDATA&f=cmID%3ACR%3BtrID%3A01)

## Resultados

Brasil superó a México por primera vez en las observaciones anuales de **2016**. En 2024, Brasil produjo **168.129 Mt** y México **88.191 Mt**, con una brecha de **79.938 Mt**. Entre 2004 y 2024, la producción de México cayó **50.5 %** y la de Brasil creció **161.9 %**. Las cifras anuales permiten comparar trayectorias y acotan el cruce a la resolución anual.

![Producción anual de crudo convencional de México y Brasil, 1990–2024](resultados/serie-1990-2024.png)

[Ver la comparación de cambios absolutos desde 2004](resultados/cambio-desde-2004.png)

## Reproducción

Descarga y extrae el CSV con las [instrucciones de datos](data/README.md). Instala las [dependencias verificadas](requirements.txt) con Python 3.13. Abre el [notebook](codigo/analisis.ipynb) desde esta carpeta o desde `codigo/` y ejecuta todas las celdas.
