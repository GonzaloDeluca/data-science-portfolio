# Data Science Portfolio (Upwork)

Este portfolio incluye proyectos reproducibles con datasets (sintéticos o de ejemplo), notebooks y reportes.
Cada carpeta sigue una estructura consistente y fácil de entender para clientes.

## Proyectos
1. **supermarket_sales_EDA** — Análisis exploratorio y visualización de un dataset de ventas.
2. **customer_satisfaction_stats** — Estadística descriptiva e inferencial (t-test, ANOVA, correlaciones).
3. **car_prices_prediction** — Modelos de regresión para predecir precios de autos.
4. **churn_classification** — Clasificación de churn de clientes.
5. **timeseries_forecast** — Pronóstico de una serie temporal de ventas con ARIMA (statsmodels).
6. **dashboard_streamlit** — App simple de Streamlit para explorar ventas.

> Nota: Los datasets en este repo son sintéticos para su distribución libre. En README de cada proyecto se listan datasets públicos equivalentes.

## Estructura de carpetas
```
project_name/
├── dataset/     # .csv de ejemplo (sintético)
├── notebooks/   # .ipynb reproducibles
├── src/         # scripts reutilizables
└── report/      # resumen ejecutivo para clientes
```

## Requisitos
- Python 3.10+
- Paquetes: pandas, numpy, matplotlib, scikit-learn, statsmodels, imbalanced-learn (opcional para churn)
- (Opcional) streamlit

## Cómo correr un proyecto
1. Crear entorno: `python -m venv .venv && source .venv/bin/activate` (Linux/Mac) o `.venv\Scripts\activate` (Windows)
2. Instalar dependencias: `pip install -r requirements.txt`
3. Abrir Jupyter y ejecutar los notebooks en `notebooks/`.

## Licencia
MIT — Usalo libremente para mostrar tu trabajo.

## 🖼️ Muestras visuales

![EDA Supermarket](assets/supermarket_revenue.png)

![Distribución Satisfaction](assets/satisfaction_hist.png)

![Car Prices RF](assets/car_prices_rf.png)

![Confusion Matrix](assets/churn_confusion.png)

![Forecast](assets/timeseries_forecast.png)

![Streamlit Demo](assets/streamlit_dashboard.png)
