# Modelo Predictivo del Factor de Carga Eólico y Solar mediante Índices Climáticos y Machine Learning

Trabajo Fin de Máster — Máster Universitario en Inteligencia Artificial, Universidad Internacional de La Rioja (UNIR).
Autor: **Simón Bosque Goni** · Director: Nicolás-Leonardo Iglesias Korjala · Julio 2026.

## Descripción

Sistema predictivo del **factor de carga (FC)** eólico y solar fotovoltaico en la península ibérica en el **horizonte subestacional (1 a 4 semanas)**, utilizando **índices climáticos globales** (AO, AAO, NAO, PNA, GBI) como variables predictoras y algoritmos de **Gradient Boosting**. El modelo Híbrido final combina, para cada energía y horizonte, el mejor de los modelos desarrollados, superando a los métodos tradicionales (climatología y persistencia).

## Estructura del repositorio

| Archivo | Descripción |
|---|---|
| `DESCARGA_INDICES_CLIMATICOS.ipynb` | Extracción y limpieza de los índices climáticos desde la NOAA/CPC. |
| `DESCARGA_ENERGIA.ipynb` | Extracción de generación y potencia instalada desde la API de datos de Red Eléctrica (REData) y cálculo del FC semanal. |
| `MIX.ipynb` | Análisis exploratorio (EDA) e ingeniería de características. |
| `Modelo_Evolucion_r2.ipynb` | Construcción y evaluación de los modelos Base, Delta, Solar, Eólico e Híbrido. |
| `df_XGBoost.csv` | Dataset final consolidado (573 registros semanales, 2015-2025, 49 columnas). |

## Fuentes de datos

- **Energía:** [API de datos de Red Eléctrica (REData)](https://www.ree.es/es/datos/apidatos) — pública, sin autenticación.
  Recursos: `generacion/estructura-generacion` (generación) y `generacion/potencia-instalada-generacion` (potencia instalada), delimitados al sistema eléctrico peninsular.
- **Índices climáticos:** [Climate Prediction Center (NOAA)](https://www.cpc.ncep.noaa.gov/) — series diarias públicas.

## Requisitos

Los cuadernos están preparados para **Google Colab**. Para ejecutarlos en local:

```bash
pip install pandas numpy requests scikit-learn xgboost matplotlib seaborn statsmodels
```

Python 3.12. El cuaderno de descarga de energía usa `requests` sobre la API pública de REData; no requiere ningún token.

## Reproducción

1. `DESCARGA_INDICES_CLIMATICOS.ipynb` y `DESCARGA_ENERGIA.ipynb` → generan las series de índices y de factor de carga.
2. `MIX.ipynb` → EDA e ingeniería de características → produce `df_XGBoost.csv`.
3. `Modelo_Evolucion_r2.ipynb` → entrena y evalúa los modelos sobre el conjunto de test (año 2025).

## Nota

Durante el desarrollo, Red Eléctrica renombró el recurso de potencia instalada de su API
(`potencia-instalada` → `potencia-instalada-generacion`); el cuaderno de descarga está actualizado al recurso vigente.
