# Proyecto 1 — Análisis Exploratorio de Datos Históricos del Mercado de Valores

🇬🇧 *English version: [README.md](README.md)*

**Curso:** BIA 240 — Data Analytics and Artificial Intelligence Project
**Programa:** Diploma in Business Intelligence Analyst, Willis College
**Autora:** Meryulis Zambrano
**Fecha:** diciembre de 2026

---

## Descripción del proyecto

Este proyecto explora un dataset real de precios diarios de acciones de **1970 a 2018** para entender su estructura, revisar su calidad e identificar observaciones inusuales antes de cualquier análisis avanzado.

El proyecto sigue el proceso:

**Detectar → Investigar → Documentar → Decidir** (y no *Detectar → Borrar*)

Es la base del **Proyecto 2: Preparación de los datos de acciones para Machine Learning**.

---

## Dataset

**Daily Historical Stock Prices (1970 – 2018)**

| Archivo | Descripción | Filas | Columnas |
|---|---|---|---|
| `historical_stocks.csv` | Información de cada valor: ticker, bolsa, nombre, sector, industria | 6,460 (6,459 después de la limpieza) | 5 |
| `historical_stock_prices.csv` | Datos diarios: open, close, adj_close, low, high, volume, date | 20,973,889 | 8 |

Los dos datasets se conectan por la columna `ticker` (relación uno a muchos).

> **Nota:** los archivos del dataset **no están incluidos** en este repositorio porque el archivo de precios pesa cerca de 1.9 GB, más que el límite de GitHub. Los datos están en la sección Files del curso ("Daily Historical Stock Prices (1970 - 2018).zip").

---

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `Project1_MeryulisZambrano.ipynb` | Notebook en inglés (entrega oficial) con código, respuestas, visualizaciones, decisiones de limpieza y resumen final |
| `Project1_MeryulisZambrano_ES.ipynb` | Versión en español del notebook (versión de estudio, con la explicación de cada paso: qué hace, para qué y cómo se interpreta) |
| `Project1_MeryulisZambrano.pdf` | Reporte técnico (en inglés) |
| `README.md` | README en inglés |
| `README_ES.md` | Este archivo |

---

## Herramientas

- **Google Colab** (Python 3)
- **pandas**: carga, limpieza y análisis de datos
- **NumPy**: transformaciones logarítmicas
- **Matplotlib**: visualizaciones
- **Google Drive**: almacenamiento del dataset grande

---

## Cómo ejecutarlo

1. Sube `Daily Historical Stock Prices (1970 - 2018).zip` a tu Google Drive (**My Drive**).
2. Abre el notebook en Google Colab.
3. Ejecuta las primeras celdas para conectar Google Drive y descomprimir los datos:
   ```python
   from google.colab import drive
   drive.mount('/content/drive')
   !unzip "/content/drive/MyDrive/Daily Historical Stock Prices (1970 - 2018).zip" -d /content/data
   ```
4. Selecciona **Runtime → Run all**.

Cargar el archivo de precios tarda cerca de 1 minuto y usa cerca de 1.3 GB de memoria.

---

## Estructura del proyecto

| Parte | Tema |
|---|---|
| 1 | Cargar y entender los datos |
| 2 | Revisar la calidad de los datos |
| 3 | Preparar y explorar la fecha |
| 4 | Explorar los datos categóricos (bolsas y sectores) |
| 5 | Explorar los datos numéricos (estadística descriptiva) |
| 6 | Investigar los valores inusuales (close y adj_close) |
| 7 | Visualizar los datos (histogramas y boxplots) |
| 8 | Explorar una acción: Amazon (AMZN) |
| Extra | Promedios mensuales, volumen con promedio móvil de 30 días y precios por década |
| Resumen | Hallazgos y preguntas futuras |

---

## Hallazgos principales

**Calidad de los datos**
- No hay filas duplicadas ni combinaciones repetidas de ticker + fecha.
- 1,440 valores no tienen sector/industria, sobre todo ETFs y fondos de inversión. Se mantuvieron, porque el faltante se explica por el tipo de valor.
- 661 registros de precios (43 tickers) tienen inconsistencias lógicas (`high` < `low`, o `close` fuera del rango `low`–`high`). Se **marcaron** en una nueva columna, `quality_issue`; no se borraron.
- 2,682 registros de los tickers **AAN** y **ELJ** tienen valores de `adj_close` imposibles (hasta 10¹⁹). Se **marcaron** en `adj_close_issue`; no se borraron.
- Se encontró una fila de encabezado ("Symbol", "NAME", "SECTOR", "INDUSTRY") dentro del dataset de valores y se **eliminó**.

**Estadística y distribuciones**
- Los precios y el volumen están **fuertemente sesgados a la derecha**: el cierre promedio (76.11) es cerca de 5 veces la mediana (15.45).
- En **escala logarítmica**, el cierre y el volumen muestran una distribución aproximadamente en forma de campana.
- Los cierres más altos (hasta $1,779,750, sobre todo del ticker **SCON** en 2000) probablemente se deben a **ajustes por reverse splits**, no a errores de digitación.

**Amazon (AMZN)**
- El precio pasó de cerca de $1.40 (1997) a $1,919.65 (2018), con caídas claras durante la crisis de las punto com (2000–2001) y la crisis financiera de 2008.
- El mayor volumen de negociación fue en 1998–1999, durante la burbuja punto com.
- Los únicos huecos largos en los datos coinciden con cierres reales del mercado: 11 de septiembre de 2001; el día de duelo nacional por el presidente Gerald Ford (2 de enero de 2007); y el huracán Sandy (octubre de 2012).

---

## Preguntas futuras

1. ¿El volumen de negociación aumenta significativamente en los períodos de grandes movimientos de precio?
2. ¿Los distintos sectores tienen distintos niveles de volatilidad de precios?

---

## Uso de inteligencia artificial

Se utilizaron herramientas de IA (Claude) como apoyo en el desarrollo y la revisión del código, las visualizaciones y la redacción del informe.
