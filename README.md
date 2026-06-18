# Financial Risk Management & Quantitative Portfolio Optimization

<p align="center">
  <em>"Transformando el ruido del mercado en decisiones de inversión estructuralmente robustas."</em>
</p>

## ¿Por qué este proyecto?
En la gestión de activos moderna, la optimización clásica de Markowitz suele fallar ante la alta correlación y el ruido de los datos financieros. Este proyecto propone una alternativa avanzada: **un motor cuantitativo que fusiona la paridad de riesgo jerárquico (HRP) con simulaciones estocásticas masivas (Monte Carlo)** para cuantificar y mitigar el riesgo sistémico de una cartera de activos de alta tecnología.

---

## Conceptos Clave Implementados

### 1. Paridad de Riesgo Jerárquico (HRP)
A diferencia de la varianza-media tradicional, utilizamos técnicas de clustering para agrupar activos por su comportamiento jerárquico real, eliminando la necesidad de invertir matrices de covarianza inestables.


### 2. Frontera Eficiente y Optimización
Comparamos nuestra asignación HRP contra la frontera eficiente teórica, validando que nuestra propuesta no solo es matemáticamente estable, sino competitiva en términos de Ratio de Sharpe.


### 3. Gestión de Riesgo (VaR):
Cuantificamos las pérdidas potenciales mediante un enfoque triple:
* **Paramétrico:** Para una visión rápida de la volatilidad.
* **Histórico:** Para capturar la realidad empírica de los activos.
* **Monte Carlo:** 10 millones de simulaciones con ajuste de Cholesky para modelar colas pesadas y escenarios de estrés extremo.


---

## Stack Tecnológico
* **Core:** Python, NumPy, SciPy (Optimización SLSQP), Pandas.
* **Finanzas:** `yfinance` (ETL), `PyPortfolioOpt` (HRP).
* **Visualización:** Plotly (Dashboards interactivos), Matplotlib.

## ¿Cómo ejecutar este motor?
1. **Clona el repositorio.**
2. **Entorno:** Asegúrate de tener instalado `pypfopt` y `plotly`.
3. **Ejecución:** Abre el notebook `Market_Risk_Analysis.ipynb`. Al ejecutar el pipeline completo, el modelo:
    - Extraerá los datos más recientes de Yahoo Finance.
    - Calculará la estructura jerárquica de tus activos.
    - Generará las proyecciones estocásticas a 30 días.
    - Mostrará el "Cono de Volatilidad" interactivo con el VaR dinámico.

---

## Valor Estratégico
Este proyecto demuestra la capacidad de diseñar sistemas que no solo "miden" el riesgo, sino que lo **gestionan estructuralmente**. Ideal para analistas de riesgo y gestores de portafolio que buscan rigor matemático y escalabilidad operativa.

---
