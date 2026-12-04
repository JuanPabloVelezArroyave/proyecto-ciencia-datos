# Bitácora de Ingeniería de Prompts — Proyecto Final de Ciencia de Datos (`prompts.md`)

## Ficha del Proyecto
* **Proyecto:** Patrones de demanda y disponibilidad en sistemas urbanos de bicicletas públicas (`proyecto-ciencia-datos`)
* **Evidencia:** GA1-220501094-01-AA1-EV09 — Proyecto final: informe analítico con apoyo de inteligencia artificial
* **Aprendiz:** Juan Pablo Vélez Arroyave
* **Programa:** Tecnólogo en Análisis y Desarrollo de Software (ADSO) — SENA (Código 228118)
* **Fecha:** 29 de noviembre de 2026
* **Asistente de IA utilizado:** Google Gemini (2026)

---

## Ejercicio Inicial de Comparación (Momento 1: Zero-Shot vs. Prompt Estructurado)
* **Prompt 00.01 (Zero-Shot inicial):** `"Dame código en Python para sacar la media de una columna."` → *Resultado:* Genérico, asume nombres ficticios (`df['col']`), no controla valores nulos ni formatea unidades.
* **Prompt 00.02 (Prompt Mejorado — Rol + Contexto + Restricciones + Formato):** `"Actúa como analista de datos senior en Python/Pandas. Tengo el DataFrame df cargado desde ../data/processed/movilidad_clima_consolidado.csv con la columna duracion_minutos (float64, en minutos). Escribe un bloque de código que calcule media, mediana, desviación estándar e IQR sin modificar df e imprima los resultados con 2 decimales."` → *Resultado:* Preciso, ejecutable sin retoques y alineado al esquema real del proyecto.

---

## Apartado 1: Planteamiento y Subpreguntas (`Prompt 01.01`)

### Prompt 01.01 — Descomposición de la pregunta analítica en subpreguntas (SP1 a SP4)
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Rol`, `Contexto estructurado`, `Restricciones`, `Formato de salida`
* **Objetivo:** Descomponer la pregunta analítica principal (EV02) en 4 subpreguntas medibles con las columnas reales del dataset procesado en EV07.
* **Prompt completo y literal:**
  > "Actúa como científico de datos senior en movilidad urbana. Mi pregunta analítica principal (EV02) es: '¿Cuáles son los factores temporales (franja horaria y día de la semana) y climatológicos (precipitación y temperatura) que determinan los picos de desabastecimiento y saturación en las estaciones de bicicletas públicas en zonas de alta congestión urbana?'. El tipo de análisis es descriptivo y diagnóstico. Tengo las columnas estacion_origen, estacion_destino, duracion_minutos, bicicletas_disponibles_origen, franja_horaria, es_desabastecimiento, workingday, weather, temp_celsius, humidity, precipitacion_mm y total_rentals. Descompón la pregunta en exactamente 4 subpreguntas concretas que puedan responderse solo con esas variables. Devuélvelas en lista numerada con etiqueta SP1 a SP4."
* **Enlace a la evidencia:** `reports/analytical_report.pdf` (Sección 1, pág. 2) y `notebooks/analytical_report.ipynb` (`Celda 00`).
* **Verificación y ajustes:** Comprobé que cada subpregunta (`SP1` a `SP4`) tiene correspondencia directa con las columnas reales de `movilidad_clima_consolidado.csv` y `clima_demanda_clean.csv`; ajusté `SP4` para incluir explícitamente el efecto de los valores atípicos (`IQR`) sobre la media y la mediana.

---

## Apartado 2: Diccionario de Datos (`Prompt 02.01`)

### Prompt 02.01 — Construcción programática del diccionario de las 23 variables
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Contexto estructurado`, `Formato de salida`, `Few-shot`
* **Objetivo:** Construir el diccionario de datos de las 23 columnas combinando `dtypes` reales de Pandas y la clasificación estadística de la EV08.
* **Prompt completo y literal:**
  > "Genera el código en Pandas para construir un DataFrame diccionario_datos con las columnas [Variable, Descripción, Tipo_Pandas, Tipo_Estadístico, Unidad] a partir de las 23 columnas reales de movilidad_clima_consolidado.csv. Toma como ejemplo estas dos filas: ('id_prestamo', 'Identificador único del viaje', str(df['id_prestamo'].dtype), 'Cualitativa nominal (ID)', 'Adimensional') y ('duracion_minutos', 'Tiempo transcurrido durante el trayecto', str(df['duracion_minutos'].dtype), 'Cuantitativa continua', 'Minutos (min)'). Asegúrate de leer el dtype dinámicamente del DataFrame."
* **Enlace a la evidencia:** `reports/analytical_report.pdf` (Sección 2, Tabla 1, págs. 3–4) y `notebooks/analytical_report.ipynb` (`Celda 03`).
* **Verificación y ajustes:** Ejecuté `Celda 03` tras cargar con `parse_dates=['fecha_hora_inicio', 'datetime_hora']` y verifiqué que las 23 filas coinciden 1 a 1 con `df.dtypes`, diferenciando identificadores numéricos (`id_prestamo`, `id_usuario`) como cualitativas nominales. *(Nota: El resumen de preparación y limpieza de EV05/EV07 en la Sección 2 fue redactado directamente por el aprendiz a partir de `data_preparation.ipynb` sin generación automática de IA).*

---

## Apartado 3: Carga y Validación (`Prompt 03.01`)

### Prompt 03.01 — Carga con rutas relativas y validaciones `assert`
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Restricciones`, `Autoverificación`
* **Objetivo:** Cargar los archivos procesados con rutas relativas y asegurar integridad automática mediante `assert`.
* **Prompt completo y literal:**
  > "Escribe una celda de carga en Python para notebooks/analytical_report.ipynb que importe pandas, numpy, matplotlib, seaborn y scipy.stats; cargue ../data/processed/movilidad_clima_consolidado.csv y ../data/processed/clima_demanda_clean.csv convirtiendo las columnas de fecha con parse_dates; muestre shape, dtypes e info(); y agregue aserciones assert para garantizar 0 nulos y unicidad de id_prestamo. No uses rutas absolutas."
* **Enlace a la evidencia:** `notebooks/analytical_report.ipynb` (`Celda 02`) y commit `feat: add data dictionary and load processed data`.
* **Verificación y ajustes:** Ejecuté `Celda 02` y comprobé `(1366, 23)` para `df`, `(2000, 14)` para `df_clima`, 0 nulos y 0 duplicados.

---

## Apartado 4: Análisis Univariado (`Prompt 04.01`)

### Prompt 04.01 — Estadísticas descriptivas cuantitativas y tablas de frecuencia cualitativas
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Paso a paso`, `Contexto estructurado`, `Formato de salida`
* **Objetivo:** Calcular medidas de tendencia central, dispersión (rango, IQR) y tablas de frecuencias absolutas y relativas.
* **Prompt completo y literal:**
  > "Paso a paso: 1) Para las columnas cuantitativas ['duracion_minutos', 'bicicletas_disponibles_origen', 'temp_celsius', 'humidity', 'precipitacion_mm', 'total_rentals'] de df, calcula con describe() una tabla resumen añadiendo las columnas rango (max - min) e IQR (Q3 - Q1). 2) Para las cualitativas ['estacion_origen', 'estado_disponibilidad', 'franja_horaria', 'weather', 'nivel_lluvia', 'workingday'], imprime tablas con value_counts() y value_counts(normalize=True)*100 redondeado a 2 decimales."
* **Enlace a la evidencia:** `reports/analytical_report.pdf` (Sección 4, Tabla 2, pág. 4) y `notebooks/analytical_report.ipynb` (`Celda 05`).
* **Verificación y ajustes:** Validé manualmente la suma al 100 % de las frecuencias relativas (`61,79 %` Normal, `22,99 %` Saturación, `15,23 %` Desabastecimiento; `69,69 %` día laboral) y contrasté media (`17,90 min`) y mediana (`18,00 min`) de duración en la Tabla 2 del informe.

---

## Apartado 5: Análisis Bivariado y por Segmentos (`Prompt 05.01`)

### Prompt 05.01 — Balance de estaciones, tabla dinámica, correlaciones, outliers IQR y prueba de hipótesis
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Encadenamiento de prompts`, `Paso a paso`, `Autoverificación`
* **Objetivo:** Calcular balance neto de estaciones, tabla dinámica estación × franja, correlaciones Pearson/Spearman, outliers IQR y prueba de hipótesis de profundización.
* **Prompt completo y literal:**
  > "Usando los resultados del análisis univariado anterior, genera el código para: 1) Calcular entradas, salidas y balance neto por estación; 2) Crear un pivot_table de la tasa porcentual de es_desabastecimiento por estacion_origen y franja_horaria; 3) Calcular correlaciones de Pearson y Spearman entre temp_celsius, humidity, precipitacion_mm y total_rentals en df_clima; 4) Evaluar el impacto de outliers 1.5*IQR comparando media con y sin atípicos; 5) Ejecutar una prueba t de Welch y U de Mann-Whitney comparando total_rentals en weather == 'Lluvia fuerte' frente al resto, reportando decisión con alfa = 0.05."
* **Enlace a la evidencia:** `reports/analytical_report.pdf` (Sección 4, pág. 7) y `notebooks/analytical_report.ipynb` (`Celdas 08, 13, 17`).
* **Verificación y ajustes:** Contrasté los resultados exactos ejecutados en Python: balance `-38` en Estadio, `-30` en Parque Berrío, `+56` en Poblado, `+12` en Universidad; 79 outliers en `precipitacion_mm` (`media_con = 1,19 mm` vs. `media_sin = 0,97 mm`, `+22,7 %`); y prueba de Welch ($t = -1,1931, p = 0,2351$) junto a Mann-Whitney ($U = 97.306,5, p = 0,2592$), confirmando que no se rechaza $H_0$.

---

## Apartado 6: Visualización de Datos (`Prompt 06.01` a `Prompt 06.06`)

### Prompt 06.01 — Figura 1: Histograma y curva KDE de duración de viajes
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Rol`, `Contexto estructurado`, `Restricciones`
* **Objetivo:** Representar la distribución univariada de la variable cuantitativa continua `duracion_minutos` (EV08) destacando media y mediana.
* **Prompt completo y literal:**
  > "Actúa como analista de datos especialista en visualización. Usando df['duracion_minutos'] (n = 1.366 viajes, en minutos), crea con Seaborn y Matplotlib un histograma de 25 bins con curva KDE, líneas verticales para la media (17,90 min) y la mediana (18,00 min), título descriptivo, ejes con unidades y leyenda. Guárdalo a 300 DPI en ../reports/figures/trip_duration_distribution.png. No inventes cifras."
* **Enlace a la evidencia:** `reports/figures/trip_duration_distribution.png`, `reports/analytical_report.pdf` (Figura 1, pág. 5) y `notebooks/analytical_report.ipynb` (`Celda 06`).
* **Verificación y ajustes:** Ejecuté `Celda 06`, verifiqué que las líneas verticales coincidieran exactamente con `17,90 min` y `18,00 min` de la Tabla 2, y redacté la interpretación en `Celda 07`.

### Prompt 06.02 — Figura 2: Gráfico de barras de entradas, salidas y balance neto por estación (con Refinamiento Iterativo)
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Rol`, `Contexto estructurado`, `Restricciones`, `Refinamiento iterativo`
* **Objetivo:** Comparar entradas vs. salidas y el balance neto (`entradas - salidas`) entre las 4 estaciones (`estacion_origen` / `estacion_destino`).
* **Prompt inicial (Versión 1):**
  > "Actúa como analista de datos. Agrupa df por estacion_origen y estacion_destino para calcular salidas, entradas y balance_neto. Crea una figura de 2 paneles en Matplotlib: barras agrupadas de entradas vs. salidas a la izquierda y barras horizontales divergentes de balance neto a la derecha. Guárdala en ../reports/figures/station_flow_balance.png."
* **Prompt de refinamiento (Versión 2 — Refinamiento iterativo):**
  > "Al inspeccionar station_flow_balance.png la leyenda del panel izquierdo tapa parcialmente la etiqueta 394 de Parque Berrío. Ajusta ylim a (0, 505), ubica la leyenda en 'upper left' con frameon=True y desplaza las anotaciones +6 unidades arriba de cada barra para evitar solapamientos."
* **Enlace a la evidencia:** `reports/figures/station_flow_balance.png`, `reports/analytical_report.pdf` (Figura 2, pág. 5) y `notebooks/analytical_report.ipynb` (`Celda 08`).
* **Verificación y ajustes:** Contrasté los conteos exactos (`Estadio: 213 vs 251 = -38`, `Parque Berrío: 364 vs 394 = -30`, `Universidad: 419 vs 407 = +12`, `Poblado: 370 vs 314 = +56`) e inspeccioné el PNG tras el refinamiento confirmando cero solapamiento.

### Prompt 06.03 — Figura 3: Diagramas de caja (Boxplots) de disponibilidad por estación y demanda por clima
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Contexto estructurado`, `Restricciones`, `Autoverificación`
* **Objetivo:** Comparar medianas, cuartiles (IQR) y dispersión de `bicicletas_disponibles_origen` por estación y de `total_rentals` por condición climática (`weather`).
* **Prompt completo y literal:**
  > "Crea una figura de 2 paneles con sns.boxplot: en el panel izquierdo muestra bicicletas_disponibles_origen por estacion_origen en df con una línea horizontal roja punteada en y=3 ('Umbral crítico <= 3 bicis'); en el panel derecho muestra total_rentals por weather en df_clima (n = 2.000 h) ordenado de Despejado a Lluvia fuerte. Incluye unidades en los ejes y guarda en ../reports/figures/availability_by_station_boxplot.png."
* **Enlace a la evidencia:** `reports/figures/availability_by_station_boxplot.png`, `reports/analytical_report.pdf` (Figura 3, pág. 6) y `notebooks/analytical_report.ipynb` (`Celda 11`).
* **Verificación y ajustes:** Al ejecutar la versión inicial surgió un `TypeError` por el argumento `legend=False` en Seaborn 0.12 (documentado en `Prompt 11.01`). Tras depurarlo, verifiqué las medianas (`~12 bicis` por estación; `200,50 alquileres/h` en Lluvia fuerte vs. `233,00` en Despejado).

### Prompt 06.04 — Figura 4: Mapa de calor (Heatmap) de desabastecimiento por estación y franja horaria
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Contexto estructurado`, `Formato de salida`, `Restricciones`
* **Objetivo:** Visualizar la tabla dinámica (`pivot_table`) de tasa de desabastecimiento crítico (`%`) cruzando `estacion_origen` y `franja_horaria`.
* **Prompt completo y literal:**
  > "Genera un pivot_table de df con el porcentaje promedio de es_desabastecimiento (multiplicado por 100 y redondeado a 2 decimales) usando estacion_origen como filas y franja_horaria ['Madrugada (0-5h)', 'Mañana (6-11h)', 'Tarde (12-17h)', 'Noche (18-23h)'] como columnas. Grafícalo con sns.heatmap usando annot=True, fmt='.2f', paleta 'YlOrRd' y barra de color con etiqueta en %. Guarda en ../reports/figures/shortage_heatmap_station_time.png."
* **Enlace a la evidencia:** `reports/figures/shortage_heatmap_station_time.png`, `reports/analytical_report.pdf` (Figura 4, pág. 6) y `notebooks/analytical_report.ipynb` (`Celda 13`).
* **Verificación y ajustes:** Comparé cada celda del mapa de calor con la salida impresa de `pivot_shortage` en `Celda 13` (`Estadio-Madrugada: 21,54 %`, `Parque Berrío-Mañana: 18,18 %`, `Universidad-Madrugada: 19,27 %`, `Poblado-Noche: 18,06 %`).

### Prompt 06.05 — Figura 5: Gráfico de líneas temporales de demanda horaria (0–23 h) por tipo de día
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Contexto estructurado`, `Restricciones`
* **Objetivo:** Analizar la evolución horaria de `total_rentals` a lo largo de las 24 horas diferenciando días laborales (`workingday = 1`) y fines de semana/festivos (`workingday = 0`).
* **Prompt completo y literal:**
  > "Agrupa df_clima (2.000 horas) por hora (0 a 23) y workingday para calcular el promedio de total_rentals. Traza un gráfico de líneas en Matplotlib comparando Día laboral (línea sólida con marcadores circulares) frente a Fin de semana / Festivo (línea discontinua con marcadores cuadrados), con ticks enteros de 0 a 23 en el eje X y unidades en el eje Y. Guarda en ../reports/figures/hourly_rentals_trend.png."
* **Enlace a la evidencia:** `reports/figures/hourly_rentals_trend.png`, `reports/analytical_report.pdf` (Figura 5, pág. 7) y `notebooks/analytical_report.ipynb` (`Celda 15`).
* **Verificación y ajustes:** Verifiqué que el eje X cubra exactamente de `0` a `23` horas y que las curvas reflejen la menor varianza de los días laborales (`69,69 %` de la muestra) frente a fines de semana.

### Prompt 06.06 — Figura 6: Diagramas de dispersión con regresión y detección visual de outliers IQR
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Rol`, `Paso a paso`, `Restricciones`
* **Objetivo:** Evaluar la relación bivariada entre variables climáticas continuas (`precipitacion_mm`, `temp_celsius`) y `total_rentals`, señalando outliers superiores a $Q_3 + 1,5 	imes 	ext{IQR}$.
* **Prompt completo y literal:**
  > "Actúa como científico de datos. Crea una figura de 2 paneles en Matplotlib/Seaborn sobre df_clima: 1) Dispersión de precipitacion_mm vs total_rentals diferenciando en azul los valores normales y en rojo los outliers superiores a Q3 + 1.5*IQR (con línea vertical punteada en el umbral y recta de tendencia regplot); 2) Dispersión de temp_celsius vs total_rentals con recta de tendencia. Guarda en ../reports/figures/precipitation_vs_rentals_scatter.png."
* **Enlace a la evidencia:** `reports/figures/precipitation_vs_rentals_scatter.png`, `reports/analytical_report.pdf` (Figura 6, pág. 7) y `notebooks/analytical_report.ipynb` (`Celda 17`).
* **Verificación y ajustes:** Contrasté las pendientes casi planas de ambas rectas de tendencia con los coeficientes calculados en `Celda 17` ($r = -0,0049, p = 0,8268$ en precipitación; $r = +0,0063, p = 0,7778$ en temperatura).

---

## Apartado 7: Hallazgos y Recomendaciones (`Prompt 07.01`)

### Prompt 07.01 — Respuesta a la pregunta principal, hallazgos clave, recomendaciones y limitaciones
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Contexto estructurado`, `Restricciones`, `Autoverificación`
* **Objetivo:** Sintetizar hallazgos, respuesta a la pregunta principal, recomendaciones y limitaciones estrictamente sobre cifras ejecutadas.
* **Prompt completo y literal:**
  > "Con base únicamente en estas salidas reales de mi notebook [pegué tablas reales de Momento 4 y 5: 1.366 viajes, 15,23 % desabastecimiento, 22,99 % saturación, Estadio -38 y 17,13 %, Parque Berrío -30 y 18,18 % mañana, Poblado +56, Lluvia fuerte -6,53 % con p=0,2351, 79 outliers de precipitación], redacta: 1) respuesta en un párrafo a la pregunta principal; 2) 4 hallazgos clave con cifra y qué implica; 3) 3 recomendaciones accionables; 4) limitaciones reales incluyendo la no significancia estadística del clima. Restricción estricta: no inventes ninguna cifra fuera de los datos suministrados."
* **Enlace a la evidencia:** `reports/analytical_report.pdf` (Secciones 5, 6 y 7, págs. 8–9) y `notebooks/analytical_report.ipynb` (`Celda 18`).
* **Verificación y ajustes:** Corregí manualmente un redondeo donde el borrador inicial citaba `0,98 mm` en lugar de `0,97 mm` (`+22,7 %`) al contrastarlo con la salida exacta de Python (`media_sin = 0.97`).

---

## Apartado 8: Redacción del Informe Analítico y Resumen Ejecutivo (`Prompt 08.01` y `Prompt 08.02`)

### Prompt 08.01 — Estructuración académica del informe en Markdown y PDF (APA 7.ª edición)
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Formato de salida`, `Rol`, `Restricciones`
* **Objetivo:** Estructurar el informe técnico completo en Markdown y PDF aplicando los 10 apartados obligatorios y citación APA 7.ª edición.
* **Prompt completo y literal:**
  > "Actúa como editor académico experto en normas APA 7.ª edición. Convierte los resultados verificados de analytical_report.ipynb en un informe analítico en reports/analytical_report.md y su versión PDF en reports/analytical_report.pdf con exactamente los 10 apartados: Portada, Resumen ejecutivo (máx. media página), Contexto y pregunta, Datos, Metodología e IA, Resultados con las 6 figuras incrustadas y tituladas, Respuesta y hallazgos, Recomendaciones, Limitaciones y Referencias reales en APA 7.ª edición (incluyendo la cita de Google Gemini)."
* **Enlace a la evidencia:** `reports/analytical_report.md`, `reports/analytical_report.pdf` (págs. 1–10) y commit `docs: add analytical report`.
* **Verificación y ajustes:** Verifiqué que todas las referencias bibliográficas (APA 2020, Few 2012, Knaflic 2015, McKinney 2022, Triola 2018, Virtanen et al. 2020, Waskom 2021, Wilke 2019 y Google 2026) fueran reales y que las 6 imágenes se renderizaran correctamente en el PDF.

### Prompt 08.02 — Síntesis del Resumen Ejecutivo (máximo media página)
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Restricciones`, `Formato de salida`, `Autoverificación`
* **Objetivo:** Condensar en un párrafo ejecutivo de máximo media página la pregunta analítica, cifras centrales, respuesta sustentada y recomendaciones principales.
* **Prompt completo y literal:**
  > "Redacta el Resumen Ejecutivo (máximo media página) para la página 2 de reports/analytical_report.pdf integrando únicamente las cifras ya verificadas: 1.366 préstamos limpios, 2.000 horas climáticas, 15,23 % desabastecimiento (208 eventos), 22,99 % saturación (314 eventos), Estadio (-38 netas; 17,13 %), Parque Berrío (-30; 18,18 % mañana), Poblado (+56), Universidad (+12), caída descriptiva de -6,53 % en lluvia fuerte con p = 0,2351, y las 3 recomendaciones operativas."
* **Enlace a la evidencia:** `reports/analytical_report.pdf` (Sección Resumen Ejecutivo, pág. 2).
* **Verificación y ajustes:** Comprobé que el bloque ocupa menos de media página en `analytical_report.pdf` y que cada número coincide 100 % con las Secciones 4, 5 y 6.

---

## Apartado 9: Versionamiento y Documentación (`Prompt 09.01`)

### Prompt 09.01 — Actualización de `README.md` y secuencia Gitflow hasta `v1.0.0`
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Contexto estructurado`, `Formato de salida`
* **Objetivo:** Actualizar `README.md` con resultados, figuras embebidas y enlace a `prompts.md`, y definir la secuencia exacta de Gitflow hasta el tag `v1.0.0`.
* **Prompt completo y literal:**
  > "Actualiza README.md para proyecto-ciencia-datos incluyendo: descripción y pregunta analítica, resumen de resultados incrustando station_flow_balance.png y shortage_heatmap_station_time.png, árbol de carpetas actualizado (incluyendo prompts.md y reports/figures/), instrucciones reproducibles y enlace directo a prompts.md. Además, dame los comandos exactos de Git para hacer los 8 commits mínimos en feature/analytical-report, fusionar a develop, fusionar a main y crear la etiqueta v1.0.0."
* **Enlace a la evidencia:** `README.md`, etiqueta `v1.0.0` en GitHub y commit `docs: update README with results and run instructions`.
* **Verificación y ajustes:** Comprobé las rutas relativas de las imágenes en Markdown (`reports/figures/...`) y verifiqué en GitHub las 4 ramas y el tag `v1.0.0`.

---

## Apartado 10: Sustentación (`Prompt 10.01`)

### Prompt 10.01 — Estructura de presentación ejecutiva y guion de sustentación
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Rol`, `Restricciones`, `Formato de salida`
* **Objetivo:** Preparar una presentación de 7 diapositivas que integre las visualizaciones clave, resultados verificados y un ejemplo real de refinamiento de prompts.
* **Prompt completo y literal:**
  > "Actúa como mentor de comunicación ejecutiva en analítica de datos. Diseña el guion y contenido de 7 diapositivas para sustentar mi proyecto: 1) Portada; 2) Problema, pregunta y subpreguntas; 3) Datos y preparación; 4) Balance de estaciones y mapa de calor (incrustando las PNG reales); 5) Evolución horaria, clima y prueba de hipótesis; 6) Respuesta, hallazgos, recomendaciones y limitaciones; 7) Ejemplo real de la bitácora (prompt inicial vs. refinado vs. verificación del error de Seaborn). Incluye notas del orador concisas."
* **Enlace a la evidencia:** `Presentacion_EV09_Sustentacion_Proyecto_Final.pptx` y video de sustentación en pantalla dividida (`analytical_report.pdf` + `prompts.md`).
* **Verificación y ajustes:** Contrasté cada dato de las diapositivas con `analytical_report.pdf` y alineé la exposición oral con el recorrido en pantalla dividida exigido en la guía de grabación.

---

## Apartado 11: Depuración de Errores (`Prompt 11.01`)

### Prompt 11.01 — Corrección de `TypeError` en `sns.boxplot` por versión de Seaborn
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Refinamiento iterativo`, `Autoverificación`, `Restricciones`
* **Objetivo:** Resolver el `TypeError` ocurrido al ejecutar `sns.boxplot(..., hue=..., legend=False)` en `Celda 11` (Figura 3).
* **Prompt completo y literal:**
  > "Al ejecutar el código del boxplot en mi entorno con Seaborn 0.12 recibí este error exacto: `TypeError: Axes.boxplot() got an unexpected keyword argument 'legend'`. Corrige únicamente la llamada a sns.boxplot para que funcione sin errores de compatibilidad en Seaborn 0.12 y 0.13 manteniendo el orden de categorías y la paleta de colores."
* **Enlace a la evidencia:** `notebooks/analytical_report.ipynb` (`Celda 11` — Figura 3) y commit `feat: export report figures`.
* **Verificación y ajustes:** Apliqué la corrección (eliminación del parámetro `legend=False` incompatible con Seaborn 0.12), re-ejecuté todo el cuaderno desde cero y confirmé la generación limpia de `availability_by_station_boxplot.png`.

---

## Sección 12: Cierre de la Bitácora

### 12.1 Matriz de Técnicas de Ingeniería de Prompts Utilizadas (9 técnicas distintas)

| Apartado | Rol | Contexto estructurado | Formato de salida | Restricciones | Few-shot | Paso a paso | Encadenamiento | Refinamiento iterativo | Autoverificación |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1. Planteamiento (`01.01`) | X | X | X | X | | | | | |
| 2. Diccionario de datos (`02.01`) | | X | X | | X | | | | |
| 3. Carga y validación (`03.01`) | | | | X | | | | | X |
| 4. Análisis univariado (`04.01`) | | X | X | | | X | | | |
| 5. Análisis bivariado (`05.01`) | | | | | | X | X | | X |
| 6. Visualización (`06.01`–`06.06`) | X | X | X | X | | X | | X | X |
| 7. Hallazgos (`07.01`) | | X | | X | | | | | X |
| 8. Informe y Resumen (`08.01`–`08.02`) | X | | X | X | | | | | X |
| 9. Versionamiento y README (`09.01`) | | X | X | | | | | | |
| 10. Sustentación (`10.01`) | X | | X | X | | | | | |
| 11. Depuración (`11.01`) | | | | X | | | | X | X |
| **Total apartados** | **4** | **6** | **7** | **8** | **1** | **3** | **1** | **2** | **6** |

### 12.2 Errores de la IA Detectados y Corregidos por el Aprendiz
1. **Incompatibilidad de versión en Seaborn (`Prompt 06.03 / 11.01`):** El código inicial propuso `sns.boxplot(..., hue=..., legend=False)`, parámetro introducido recién en Seaborn 0.13 que generó `TypeError: Axes.boxplot() got an unexpected keyword argument 'legend'` al ejecutarse en el entorno local. Se corrigió tras ejecutar y probar la celda.
2. **Solapamiento visual de leyenda (`Prompt 06.02`):** En la primera versión de `station_flow_balance.png`, la leyenda del panel izquierdo cubría parcialmente el valor `394` de Parque Berrío. Se detectó al inspeccionar visualmente el PNG y se ajustó `ylim(0, 505)` con etiqueta desplazada.
3. **Imprecisión de redondeo en texto narrativo (`Prompt 07.01`):** En un borrador preliminar de conclusiones se citó la media sin outliers de precipitación como `0,98 mm` (+21,4 %), mientras la salida verificada de Pandas arrojó `0,97 mm` (+22,7 %). Se corrigió tanto en el Notebook como en el informe final.

### 12.3 Reflexión Final sobre el Uso de la IA en Ciencia de Datos
El uso sistemático de técnicas de ingeniería de prompts aceleró notablemente la escritura de código en Pandas/Seaborn, la estructuración estadística y la redacción bajo normas APA 7.ª edición. No obstante, la experiencia comprobó que **la IA no sustituye el criterio ni la verificación técnica del analista**: entregar prompts vagos (zero-shot) produce código genérico inútil, y aceptar salidas sin ejecutarlas habría dejado errores reales de librería (`Seaborn`), solapamientos en gráficas y discrepancias decimales. Cuando se suministran contexto exacto, restricciones claras y cifras verificadas, el asistente actúa como un multiplicador de productividad y rigor técnico.

### 12.4 Declaración de Uso Responsable de Inteligencia Artificial
Yo, **Juan Pablo Vélez Arroyave**, declaro que utilicé **Google Gemini** exclusivamente como herramienta de apoyo técnico y redacción asistida en el desarrollo de esta evidencia (`GA1-220501094-01-AA1-EV09`). Todo el código entregado fue ejecutado y depurado de forma reproducible, todas las cifras presentadas en el informe coinciden exactamente con las salidas del cuaderno `notebooks/analytical_report.ipynb`, todas las referencias bibliográficas fueron verificadas, no se compartieron datos personales ni confidenciales con el asistente de IA y asumo plena responsabilidad sobre el contenido, los resultados y su sustentación oral.
