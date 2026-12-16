# # Proyecto final - Análisis de vehículos usados

## Descripción del proyecto

Análisis de los factores asociados a los precios de publicación de vehículos usados en Argentina, utilizando Python para la limpieza, transformación, exploración y visualización de datos.

El conjunto de datos fue recopilado mediante extracción de información de un sitio web argentino a principios de enero de 2023. Contiene **510 publicaciones y 12 variables** relacionadas con las características de los vehículos y sus precios.

El análisis busca responder la siguiente pregunta:

**¿Qué características de los vehículos usados están más relacionadas con sus precios de publicación en Argentina?**

## Objetivos

- Analizar la distribución de las publicaciones según marca, año de fabricación y otras características.
- Comparar los precios según el año, la marca, el kilometraje, el combustible, la transmisión y la carrocería.
- Identificar relaciones y patrones entre las variables.
- Obtener indicadores clave que permitan resumir los resultados.

## Herramientas utilizadas

- **Python:** lenguaje de programación.
- **Pandas:** limpieza, transformación y análisis de datos.
- **Matplotlib y Seaborn:** visualización de resultados.
- **Jupyter Notebook:** desarrollo y documentación del análisis.

## Contenido del repositorio

- `Proyecto_Final_Analisis_Vehiculos_Usados.ipynb`: notebook con el proceso de limpieza, análisis exploratorio, indicadores, visualizaciones y conclusiones.
- **Fuente de datos:** [Argentina Car Prices - Kaggle](https://www.kaggle.com/datasets/ahmettalhabektas/argentina-car-prices).

## Principales aspectos analizados

- Distribución de publicaciones por marca y año de fabricación.
- Comparación de precios en pesos argentinos y dólares estadounidenses.
- Relación entre kilometraje y precio de publicación.
- Diferencias de precios según combustible, transmisión y tipo de carrocería.

## Consideraciones y limitaciones

El análisis se basa en una muestra de 510 publicaciones y no necesariamente representa la totalidad del mercado argentino de vehículos usados.

Los valores corresponden a **precios de publicación**, no a precios finales de venta. Además, los registros expresados en pesos y dólares se analizan por separado para evitar comparaciones entre monedas diferentes.

Los resultados permiten identificar asociaciones y patrones dentro de la muestra, pero no establecer relaciones de causalidad.

## Autor

Proyecto desarrollado de manera individual como trabajo final de análisis de datos.
