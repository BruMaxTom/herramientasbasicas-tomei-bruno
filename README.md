# Capannone Paradiso | Análisis comercial 2025

**Autor:** Bruno Maximiliano Tomei  
**Curso:** Herramientas básicas para el Análisis de Datos – UTN BA  
**Cohorte:** Diciembre 2026

## Objetivo

El presente proyecto tiene como objetivo analizar el desempeño comercial de una cadena gastronómica durante 2025, identificando tendencias de ingresos, diferencias entre sucursales y preferencias de consumo mediante herramientas de análisis y visualización de datos.

## Dataset

Se utilizó un conjunto de datos sintéticos inspirado en una cadena gastronómica de seis sucursales. Los datos fueron generados con fines exclusivamente académicos y no representan información comercial real de la empresa.

El dataset original contiene 125.074 registros y 16 variables, incluyendo fechas, productos, cantidades, precios, costos, descuentos y canales de venta.

- [Dataset original](data/raw/capannone_paradiso_ventas_2025.csv)
- [Dataset procesado](data/dataset_limpio.csv)

## Metodología

El proyecto se desarrolló en las siguientes etapas:

1. Carga e inspección del dataset.
2. Eliminación de duplicados y tratamiento de valores faltantes.
3. Normalización de categorías, fechas y valores atípicos.
4. Cálculo de ingresos, costos directos y márgenes brutos.
5. Análisis exploratorio y creación de visualizaciones.
6. Desarrollo de un dashboard interactivo en Power BI.

Luego del proceso de limpieza se obtuvieron 124.764 registros válidos para el análisis.

## Principales resultados

- Diciembre presentó los mayores ingresos, alcanzando aproximadamente $293,5 millones.
- Palermo fue la sucursal con mayores ingresos anuales, con $620,6 millones.
- La Pizza Margherita fue el producto más vendido, con 15.086 unidades.

Los resultados permiten identificar tendencias comerciales y diferencias de desempeño entre las distintas sucursales.

## Herramientas utilizadas

Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab, Power BI y GitHub.

## Archivos del proyecto

- [Notebook de análisis](notebooks/Capannone_Paradiso_2025.ipynb)
- [Dashboard interactivo](dashboard/Capannone_Paradiso_2025.pbix)

## Fuentes y documentación

- [Pandas](https://pandas.pydata.org/docs/)
- [Matplotlib](https://matplotlib.org/stable/)
- [Seaborn](https://seaborn.pydata.org/)
- [Microsoft Power BI](https://learn.microsoft.com/es-es/power-bi/)

Proyecto realizado con fines académicos.
