# Informe Analítico: Patrones de Demanda y Disponibilidad en Sistemas Urbanos de Bicicletas Públicas

**Autor:** Juan Pablo Vélez Arroyave  
**Institución:** Servicio Nacional de Aprendizaje (SENA)  
**Programa de Formación:** Tecnólogo en Análisis y Desarrollo de Software (ADSO) — Código 228118  
**Competencia:** 220501094 — Estructurar propuesta técnica de servicio de tecnología de la información según requisitos técnicos y normativa  
**Evidencia:** GA1-220501094-01-AA1-EV09 — Proyecto final: informe analítico de la idea de proyecto de ciencia de datos con apoyo de inteligencia artificial  
**Instructor:** Carlos Enrique Navia Torres  
**Fecha:** 29 de noviembre de 2026  

---

## 2. Resumen Ejecutivo

El presente estudio cierra el ciclo completo de analítica de datos (EV02 a EV09) sobre la operación de sistemas urbanos de bicicletas compartidas, con el propósito de responder: *¿Cuáles son los factores temporales (franja horaria y día de la semana) y climatológicos (precipitación y temperatura) que determinan los picos de desabastecimiento y saturación en las estaciones de bicicletas públicas en zonas de alta congestión urbana?*

Tras integrar **1.366 registros limpios de préstamos** con **2.000 observaciones meteorológicas horarias**, los resultados evidencian que el **15,23 %** de los retiros (208 eventos) ocurre en estado de desabastecimiento crítico (`<= 3` bicicletas disponibles) y el **22,99 %** (314 eventos) en condición de saturación (`> 18` bicicletas). El principal determinante operativo en la muestra es la **asimetría espacial y horaria del flujo**: **Estación Estadio** (`-38` bicicletas netas; **17,13 %** de desabastecimiento, llegando a **21,54 %** en madrugada) y **Parque Berrío** (`-30` netas; pico de **18,18 %** en la mañana) operan en déficit recurrente, mientras **Estación Poblado** (`+56`) y **Universidad** (`+12`) acumulan excedentes. Aunque en **Lluvia fuerte** la demanda horaria cae un **6,53 %** (212,90 vs. 227,77 alquileres/h), las pruebas estadísticas no muestran significancia ($t = -1,1931, p = 0,2351$), lo que refleja limitaciones de cobertura de la muestra. Se recomienda implementar rutas dinámicas de rebalanceo por ventana horaria desde Poblado/Universidad hacia Estadio/Parque Berrío, activar alertas tempranas en el umbral de 4 bicicletas y conectar telemetría en vivo (EnCicla + SIATA) para modelado predictivo.

---

## 3. Contexto y Pregunta Analítica

Los sistemas públicos de bicicletas compartidas promueven la micromovilidad sostenible, pero enfrentan un desafío logístico permanente: el desequilibrio de inventario entre estaciones de origen y destino. Cuando una estación se vacía o se queda sin anclajes libres para devoluciones, disminuye la confiabilidad percibida del servicio y aumentan los costos de rebalanceo reactivo.

* **Tipo de análisis:** Descriptivo y Diagnóstico (definido en EV02).
* **Pregunta analítica principal:** *¿Cuáles son los factores temporales (franja horaria y día de la semana) y climatológicos (precipitación y temperatura) que determinan los picos de desabastecimiento y saturación en las estaciones de bicicletas públicas en zonas de alta congestión urbana?*
* **Subpreguntas analíticas:**
  1. **SP1:** ¿Qué estaciones presentan mayor tasa de desabastecimiento crítico (`<= 3` bicicletas) y cuál es su balance neto de flujo entre entradas y salidas?
  2. **SP2:** ¿Cómo varían la tasa de desabastecimiento y la demanda horaria según la franja horaria, la hora del día y el tipo de día (laboral vs. fin de semana)?
  3. **SP3:** ¿Qué relación estadística existe entre precipitación, temperatura, humedad y condición climática frente a la demanda horaria y disponibilidad en estaciones?
  4. **SP4:** ¿Cómo se distribuyen la duración de los viajes y la precipitación horaria, y cómo influyen los valores atípicos (IQR) sobre las métricas centrales?

---

## 4. Datos: Fuentes, Diccionario y Preparación

### 4.1 Fuentes de Datos y Confiabilidad
El proyecto integra dos fuentes abiertas evaluadas en la EV03:
1. **Datos Abiertos Colombia (EnCicla — Movilidad Urbana):** Registros estructurados de préstamos (`prestamos_bicicletas_colombia.csv`, 1.500 registros iniciales), confiabilidad alta al originarse en sensores IoT en tótems de anclaje y registros institucionales.
2. **Kaggle Datasets (*Bike Sharing Demand Dataset*):** Serie meteorológica y de demanda horaria (`bike_sharing_demand_kaggle.csv`, 2.000 horas), referencia internacional validada para análisis diagnóstico clima-demanda.

### 4.2 Resumen de Preparación y Limpieza (EV05 y EV07)
En el diagnóstico inicial (`notebooks/data_quality.ipynb`) se identificaron 181 valores nulos en préstamos, 145 en clima, columnas temporales como `object`, 3 duraciones negativas (`-5,0 min`), 2 valores extremos (`480,0 min`) y 2 humedades físicamente imposibles (`145,0 %`). Mediante el pipeline encadenado con `.pipe()` en `notebooks/data_preparation.ipynb` se eliminaron los registros sin estación de origen/destino (quedando **1.366 viajes válidos**), se imputaron duraciones por mediana de ruta, se corrigió `humidity > 100 %` mediante interpolación temporal lineal, se convirtieron fechas a `datetime64[ns]` y se consolidó `data/processed/movilidad_clima_consolidado.csv` (**1.366 filas × 23 columnas**, 0 nulos, 0 duplicados) mediante un `merge(..., validate='many_to_one')` por hora exacta (`datetime_hora`) con 100 % de cobertura meteorológica.

### 4.3 Diccionario de Datos (`movilidad_clima_consolidado.csv`)

| Variable | Descripción | Tipo en Pandas | Tipo Estadístico | Unidad |
| :--- | :--- | :--- | :--- | :--- |
| `id_prestamo` | Identificador único del préstamo | `int64` | Cualitativa nominal (ID) | Adimensional |
| `id_usuario` | Identificador anonimizado del usuario | `int64` | Cualitativa nominal (ID) | Adimensional |
| `estacion_origen` | Estación donde inicia el préstamo | `object` | Cualitativa nominal | Categoría |
| `estacion_destino` | Estación donde finaliza el viaje | `object` | Cualitativa nominal | Categoría |
| `fecha_hora_inicio` | Fecha y hora exacta de retiro | `datetime64[ns]` | Cuantitativa continua (Temporal) | YYYY-MM-DD HH:MM:SS |
| `duracion_minutos` | Duración total del recorrido | `float64` | Cuantitativa continua | Minutos (min) |
| `bicicletas_disponibles_origen` | Inventario disponible al momento del retiro | `int64` | Cuantitativa discreta | Bicicletas (unidades) |
| `hora` | Hora del día extraída (0 a 23) | `int64` | Cuantitativa discreta (Cíclica) | Hora (0-23 h) |
| `dia_semana_num` | Índice del día de la semana (0=Lunes...6=Domingo) | `int64` | Cualitativa ordinal | Índice 0-6 |
| `dia_semana` | Nombre del día de la semana | `object` | Cualitativa ordinal | Día |
| `franja_horaria` | Bloque horario (Madrugada, Mañana, Tarde, Noche) | `object` | Cualitativa ordinal | Franja horaria |
| `estado_disponibilidad` | Nivel operativo (Crítico, Normal, Saturación) | `object` | Cualitativa ordinal | Nivel operativo |
| `es_desabastecimiento` | Indicador de inventario crítico (`<= 3` bicis) | `int64` | Cualitativa nominal dicotómica | Binario (0/1) |
| `datetime_hora` | Marca temporal truncada a hora exacta | `datetime64[ns]` | Cuantitativa continua (Temporal) | YYYY-MM-DD HH:00:00 |
| `season` | Estación del año | `object` | Cualitativa nominal | Categoría |
| `workingday` | Día laboral (1) vs. fin de semana/festivo (0) | `int64` | Cualitativa nominal dicotómica | Binario (0/1) |
| `weather` | Condición climática predominante | `object` | Cualitativa ordinal | Categoría climática |
| `temp_celsius` | Temperatura ambiente horaria | `float64` | Cuantitativa continua | Grados Celsius (°C) |
| `humidity` | Porcentaje de humedad relativa | `float64` | Cuantitativa continua | Porcentaje (%) |
| `precipitacion_mm` | Precipitación acumulada en la hora | `float64` | Cuantitativa continua | Milímetros (mm) |
| `nivel_lluvia` | Clasificación de lluvia por milímetros | `object` | Cualitativa ordinal | Nivel de lluvia |
| `rango_temperatura` | Clasificación térmica (Fresco, Templado, Cálido) | `object` | Cualitativa ordinal | Rango térmico |
| `total_rentals` | Demanda horaria agregada en la red | `int64` | Cuantitativa discreta | Alquileres / hora |

---

## 5. Metodología y Uso de Inteligencia Artificial

El análisis fue desarrollado en Python 3 dentro del cuaderno reproducible `notebooks/analytical_report.ipynb`, utilizando **Pandas** y **NumPy** para agregaciones (`describe`, `value_counts`, `groupby`, `pivot_table`), **Matplotlib** y **Seaborn** para seis visualizaciones seleccionadas según las directrices de la EV08 (Wilke, 2019; Knaflic, 2015), y **SciPy** (`scipy.stats`) para coeficientes de correlación de Pearson/Spearman y contraste de hipótesis (prueba $t$ de Welch y prueba no paramétrica $U$ de Mann-Whitney, con nivel de significancia $lpha = 0,05$).

**Uso responsable y documentado de Inteligencia Artificial:** Se utilizó **Google Gemini** como asistente técnico en los 11 apartados documentados en `prompts.md`, aplicando **9 técnicas distintas de ingeniería de prompts** (rol, contexto estructurado, formato de salida, restricciones, paso a paso, few-shot, encadenamiento de prompts, refinamiento iterativo y autoverificación). Todo código fue ejecutado localmente, cada cifra fue contrastada directamente contra la salida del cuaderno, se corrigió un error real de compatibilidad de Seaborn (`legend=False` en `boxplot`) y jamás se compartieron datos personales sensibles.

---

## 6. Resultados: Análisis Univariado y Bivariado

### 6.1 Análisis Univariado de Variables Clave

| Variable Cuantitativa ($n = 1.366$) | Media | Mediana | Desv. Est. | Mínimo | Q1 (25 %) | Q3 (75 %) | Máximo | IQR |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `duracion_minutos` (min) | 17,90 | 18,00 | 7,31 | 0,20 | 13,10 | 22,70 | 38,40 | 9,60 |
| `bicicletas_disponibles_origen` (u.) | 11,82 | 12,00 | 7,11 | 0,00 | 6,00 | 18,00 | 24,00 | 12,00 |
| `temp_celsius` (°C) | 21,91 | 21,64 | 5,64 | 12,03 | 17,05 | 26,77 | 31,97 | 9,73 |
| `humidity` (%) | 66,94 | 66,80 | 18,78 | 35,00 | 50,60 | 83,20 | 100,00 | 32,60 |
| `precipitacion_mm` (mm) | 1,19 | 0,81 | 1,18 | 0,00 | 0,37 | 1,59 | 6,81 | 1,22 |
| `total_rentals` (alquileres/h) | 230,74 | 226,00 | 131,84 | 6,00 | 116,00 | 351,00 | 449,00 | 235,00 |

En variables cualitativas, la disponibilidad operativa se distribuye en **Operación Normal (61,79 %, 844 viajes)**, **Alta Ocupación / Saturación (22,99 %, 314 viajes)** y **Desabastecimiento Crítico (15,23 %, 208 viajes)**. El **69,69 %** de los registros ocurre en días laborales (`952` viajes) y el clima predominante es **Despejado (52,49 %)** seguido de **Nublado (25,18 %)**, **Lluvia ligera (17,57 %)** y **Lluvia fuerte (4,76 %)**.

![Figura 1. Distribución de la duración de viajes en bicicletas públicas](figures/trip_duration_distribution.png)

*Figura 1.* Distribución de frecuencias y densidad KDE de la duración de los viajes ($n = 1.366$). La simetría entre la media (**17,90 min**) y la mediana (**18,00 min**) confirma trayectos urbanos cortos con alta velocidad de rotación de flota.

![Figura 2. Volumen de entradas vs. salidas y balance neto por estación](figures/station_flow_balance.png)

*Figura 2.* Comparación de entradas frente a salidas (panel izquierdo) y balance neto de flujo por estación (panel derecho). **Estación Poblado (`+56`)** y **Universidad (`+12`)** actúan como receptoras netas, mientras **Estación Estadio (`-38`)** y **Parque Berrío (`-30`)** presentan déficit sostenido.

### 6.2 Análisis Bivariado, por Segmentos, Outliers y Prueba de Hipótesis

![Figura 3. Distribución de bicicletas disponibles por estación y demanda horaria por clima](figures/availability_by_station_boxplot.png)

*Figura 3.* Diagramas de caja y bigotes comparando el inventario por estación frente al umbral crítico de 3 bicicletas (izquierda) y la demanda horaria por estado meteorológico en las 2.000 horas observadas (derecha). **Lluvia fuerte** registra la mediana más baja (**200,50 alquileres/h** frente a **233,00** en clima despejado).

![Figura 4. Mapa de calor de tasa de desabastecimiento por estación y franja horaria](figures/shortage_heatmap_station_time.png)

*Figura 4.* Mapa de calor de la tasa de desabastecimiento crítico (%) cruzando estación y franja horaria. Destacan los picos en **Estadio en Madrugada (21,54 %)**, **Universidad en Madrugada (19,27 %)** y **Tarde (17,48 %)**, **Parque Berrío en Mañana (18,18 %)** y **Poblado en Noche (18,06 %)**.

![Figura 5. Evolución horaria de la demanda promedio por tipo de día](figures/hourly_rentals_trend.png)

*Figura 5.* Serie temporal horaria (0 a 23 h) diferenciada por tipo de día ($n = 2.000$ h). Los días laborales mantienen un promedio más estable alrededor de 226 alquileres/h, mientras los fines de semana/festivos presentan mayor amplitud entre picos y valles.

![Figura 6. Diagrama de dispersión de precipitación y temperatura frente a demanda horaria](figures/precipitation_vs_rentals_scatter.png)

*Figura 6.* Relación bivariada entre precipitación (destacando outliers superiores a 1,5 × IQR) y temperatura frente a la demanda horaria. Las correlaciones lineales en `df_clima` ($n = 2.000$ h) son cercanas a cero: temperatura ($r = +0,0063, p = 0,7778$), humedad ($r = -0,0186, p = 0,4066$) y precipitación ($r = -0,0049, p = 0,8268$).

**Análisis de outliers y prueba de hipótesis:** Bajo el criterio $1,5 	imes 	ext{IQR}$ sobre el consolidado ($n = 1.366$), `precipitacion_mm` concentra **79 valores atípicos (`5,78 %`, > 3,42 mm)** que elevan la media de **0,97 mm** (sin atípicos) a **1,19 mm** (**+22,7 %**), mientras `duracion_minutos` solo registra 4 outliers leves (**0,29 %**) con impacto despreciable (`17,90` vs. `17,84 min`). Al contrastar la demanda bajo **Lluvia fuerte** ($n = 110$, media $= 212,90$, mediana $= 200,50$) frente al resto de climas ($n = 1.890$, media $= 227,77$, mediana $= 231,50$), la caída descriptiva es del **-6,53 %**, pero la prueba $t$ de Welch ($t = -1,1931, p = 0,2351$) y $U$ de Mann-Whitney ($U = 97.306,5, p = 0,2592$) **no permiten rechazar $H_0$** ($lpha = 0,05$).

---

## 7. Respuesta a la Pregunta Analítica y Hallazgos Clave

**Respuesta a la pregunta analítica principal:** En el conjunto de datos consolidado (**1.366 viajes** cruzados con **2.000 horas climáticas**), los picos de desabastecimiento (**15,23 %**, 208 eventos) y saturación (**22,99 %**, 314 eventos) responden principalmente a la **asimetría espacial y horaria entre estaciones**: **Estación Estadio** (`-38` netas; **17,13 %** de desabastecimiento, con pico de **21,54 %** en madrugada) y **Parque Berrío** (`-30` netas; pico de **18,18 %** en la mañana) pierden inventario de forma sistemática, mientras **Poblado** (`+56`) y **Universidad** (`+12`) concentran el excedente. En el eje climatológico, aunque la lluvia fuerte se asocia con una caída descriptiva del **6,53 %** en alquileres por hora (212,90 vs. 227,77) y escenarios combinados de lluvia > 2 mm elevan el desabastecimiento puntual en Estadio/Parque Berrío hasta **29,17 %–33,33 %**, no se confirma una relación lineal estadísticamente significativa ($p = 0,2351$) con el tamaño y naturaleza actual de la muestra.

### Hallazgos Clave
1. **Desequilibrio estructural compensable sin nueva flota:** El excedente combinado de Poblado (`+56`) y Universidad (`+12`) equivale exactamente al déficit conjunto de Estadio (`-38`) y Parque Berrío (`-30`), demostrando que el problema es de redistribución y no de tamaño total de flota.
2. **Estacionalidad intradiaria específica por nodo:** El riesgo máximo se desplaza por franja horaria: madrugada en Estadio (**21,54 %**) y Universidad (**19,27 %**), mañana en Parque Berrío (**18,18 %**), tarde en Universidad (**17,48 %**) y noche en Poblado (**18,06 %**).
3. **Ciclos de rotación menores a 20 minutos:** La duración media de **17,90 min** (mediana **18,00 min**) implica que una estación puede pasar de estado normal a crítico en menos de una hora sin intervención preventiva.
4. **Sensibilidad de la media de precipitación a aguaceros extremos:** Los **79 outliers (`5,78 %`)** inflan la media de precipitación en un **22,7 %**, por lo que la mediana (**0,81 mm**) y el IQR son las métricas robustas adecuadas para monitoreo climático.

---

## 8. Recomendaciones Accionables

1. **Rutas de rebalanceo programadas por franja horaria:** Ejecutar traslados preventivos desde **Estación Poblado** y **Universidad** hacia **Parque Berrío** antes de las 06:00 h (para mitigar el **18,18 %** matutino) y hacia **Estación Estadio** al cierre de la tarde/noche (para prevenir el **16,67 %–21,54 %** nocturno-madrugada).
2. **Sistema de alertas operativas tempranas (umbral preventivo):** Activar avisos automáticos cuando una estación alcance `<= 4` bicicletas disponibles o `>= 19` bicicletas ancladas, evitando llegar al estado crítico observado en el **38,22 %** combinado de los viajes (**15,23 %** desabastecimiento + **22,99 %** saturación).
3. **Integración de datos reales continuos para modelado predictivo:** Conectar el pipeline validado en `notebooks/data_preparation.ipynb` a las APIs en vivo de Datos Abiertos (EnCicla) y estaciones meteorológicas locales (SIATA) durante 12 meses para re-evaluar la elasticidad climática y entrenar modelos predictivos de demanda por estación.

---

## 9. Limitaciones y Próximos Pasos

* **Limitaciones identificadas:** (a) Cobertura acotada a 4 estaciones y ventana temporal de cruce de 27 días (`2025-01-01` al `2025-01-27`); (b) los conjuntos de prototipado reproducibles no incorporan dependencia lineal fuerte entre meteorología y volumen de alquileres, lo que explica los valores $p > 0,05$; (c) no se dispone de la capacidad exacta de anclajes físicos por estación ni de registro de festivos locales o eventos masivos.
* **Próximos pasos:** Sustituir las muestras de prototipado por series reales anuales, añadir capacidad instalada por estación, desplegar un tablero interactivo en **Streamlit** y evaluar algoritmos de pronóstico de series temporales.

---

## 10. Referencias

American Psychological Association. (2020). *Publication manual of the American Psychological Association* (7th ed.). https://doi.org/10.1037/0000165-000

Few, S. (2012). *Show me the numbers: Designing tables and graphs to enlighten* (2nd ed.). Analytics Press.

Google. (2026). *Gemini* [Modelo de lenguaje de gran tamaño]. https://gemini.google.com/

Hunter, J. D., & Droettboom, M. (2019). *Matplotlib: Visualization with Python*. Matplotlib Development Team. https://matplotlib.org/

Knaflic, C. N. (2015). *Storytelling with data: A data visualization guide for business professionals*. John Wiley & Sons.

McKinney, W. (2022). *Python for data analysis: Data wrangling with pandas, NumPy, and Jupyter* (3rd ed.). O'Reilly Media.

Triola, M. F. (2018). *Estadística* (12.ª ed.). Pearson Educación.

Virtanen, P., Gommers, R., Oliphant, T. E., Haberland, M., Reddy, T., Cournapeau, D., Burovski, E., Peterson, P., Weckesser, W., Bright, J., van der Walt, S. J., Brett, M., Wilson, J., Millman, K. J., Mayorov, N., Nelson, A. R. J., Jones, E., Kern, R., Larson, E., ... SciPy 1.0 Contributors. (2020). SciPy 1.0: Fundamental algorithms for scientific computing in Python. *Nature Methods*, *17*(3), 261–272. https://doi.org/10.1038/s41592-019-0686-2

Waskom, M. L. (2021). Seaborn: Statistical data visualization. *Journal of Open Source Software*, *6*(60), 3021. https://doi.org/10.21105/joss.03021

Wilke, C. O. (2019). *Fundamentals of data visualization: A primer on making informative and compelling figures*. O'Reilly Media.
