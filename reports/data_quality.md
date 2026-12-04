# Data Quality Diagnosis & Processing Report (`reports/data_quality.md`)

**Proyecto:** Patrones de demanda y disponibilidad en sistemas urbanos de bicicletas públicas  
**Evidencias:** GA1-220501094-01-AA1-EV05 (Diagnóstico) → GA1-220501094-01-AA1-EV07 (Preparación y estructuración)  
**Autor:** Juan Pablo Vélez Arroyave  

---

## 1. Diagnóstico Inicial (EV05) vs. Estado Final Validado (EV07)

| Dataset | Filas Antes | Filas Después | Nulos Antes | Nulos Después | Tratamiento Aplicado en `data_preparation.ipynb` |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `prestamos_bicicletas_colombia.csv` | 1.500 | 1.366 | 181 | 0 | Conversión `datetime64`, eliminación de filas sin estación origen/destino, corrección de 3 duraciones `<=0` y outliers IQR (`480 min`) imputados por mediana de ruta. |
| `bike_sharing_demand_kaggle.csv` | 2.000 | 2.000 | 145 | 0 | Conversión `datetime64`, corrección de 2 humedades `>100%` (`145%`), interpolación lineal temporal en `temp_celsius`/`humidity` y `ffill` en `weather`. |

---

## 2. Principales Indicadores Obtenidos (EV07)
* **Balance neto de flujo (`entradas - salidas`):**
  * **Déficit (Desabastecimiento):** Estación Estadio (`-38`, tasa crítica `17,13 %`) y Estación Parque Berrío (`-30`, tasa crítica `13,96 %`).
  * **Excedente (Saturación):** Estación Poblado (`+56`) y Estación Universidad (`+12`).
* **Impacto meteorológico:** En horas de **Lluvia fuerte**, la demanda promedio desciende a **212,90** alquileres/hora (mediana **200,50**) frente a **231,19** en clima nublado y **225,26** despejado.
* **Integración relacional (`merge`):** Consolidación `many_to_one` por hora exacta (`datetime_hora`) generando `data/processed/movilidad_clima_consolidado.csv` (**1.366 filas × 23 columnas**, 100 % cobertura climática).
