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
* **Prompt Zero-Shot inicial:** `"Dame código en Python para sacar la media de una columna."` → *Resultado:* Genérico, asume nombres ficticios (`df['col']`), no controla valores nulos ni formatea unidades.
* **Prompt Mejorado (Rol + Contexto + Restricciones + Formato):** `"Actúa como analista de datos senior en Python/Pandas. Tengo el DataFrame df cargado desde ../data/processed/movilidad_clima_consolidado.csv con la columna duracion_minutos (float64, en minutos). Escribe un bloque de código que calcule media, mediana, desviación estándar e IQR sin modificar df e imprima los resultados con 2 decimales."` → *Resultado:* Preciso, ejecutable sin retoques y alineado al esquema real del proyecto.

---

## Apartado 1: Planteamiento y Subpreguntas
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Rol`, `Contexto estructurado`, `Restricciones`, `Formato de salida`
* **Objetivo:** Descomponer la pregunta analítica principal (EV02) en 4 subpreguntas medibles con las columnas reales del dataset procesado en EV07.
* **Prompt completo y literal:**
  > "Actúa como científico de datos senior en movilidad urbana. Mi pregunta analítica principal (EV02) es: '¿Cuáles son los factores temporales (franja horaria y día de la semana) y climatológicos (precipitación y temperatura) que determinan los picos de desabastecimiento y saturación en las estaciones de bicicletas públicas en zonas de alta congestión urbana?'. El tipo de análisis es descriptivo y diagnóstico. Tengo las columnas estacion_origen, estacion_destino, duracion_minutos, bicicletas_disponibles_origen, franja_horaria, es_desabastecimiento, workingday, weather, temp_celsius, humidity, precipitacion_mm y total_rentals. Descompón la pregunta en exactamente 4 subpreguntas concretas que puedan responderse solo con esas variables. Devuélvelas en lista numerada con etiqueta SP1 a SP4."
* **Enlace a la evidencia:** `notebooks/analytical_report.ipynb` (Celda 1 — Momento 2) y `reports/analytical_report.md` (Sección 3).
* **Verificación y ajustes:** Comprobé que cada subpregunta (SP1 a SP4) tiene correspondencia directa con las columnas reales de `movilidad_clima_consolidado.csv` y `clima_demanda_clean.csv`; ajusté SP4 para incluir explícitamente el efecto de los outliers IQR sobre la media y mediana.

---

## Apartado 2: Diccionario de Datos
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Contexto estructurado`, `Formato de salida`, `Few-shot`
* **Objetivo:** Construir el diccionario de datos de las 23 columnas combinando `dtypes` reales de Pandas y clasificación estadística de EV08.
* **Prompt completo y literal:**
  > "Genera el código en Pandas para construir un DataFrame diccionario_datos con las columnas [Variable, Descripción, Tipo_Pandas, Tipo_Estadístico, Unidad] a partir de las 23 columnas reales de movilidad_clima_consolidado.csv. Toma como ejemplo estas dos filas: ('id_prestamo', 'Identificador único del viaje', str(df['id_prestamo'].dtype), 'Cualitativa nominal (ID)', 'Adimensional') y ('duracion_minutos', 'Tiempo transcurrido durante el trayecto', str(df['duracion_minutos'].dtype), 'Cuantitativa continua', 'Minutos (min)'). Asegúrate de leer el dtype dinámicamente del DataFrame."
* **Enlace a la evidencia:** `notebooks/analytical_report.ipynb` (Celda 4) y `reports/analytical_report.md` (Sección 4.3).
* **Verificación y ajustes:** Ejecuté la celda tras cargar con `parse_dates=['fecha_hora_inicio', 'datetime_hora']` y verifiqué que las 23 filas coinciden 1 a 1 con `df.dtypes`, diferenciando identificadores numéricos (`id_prestamo`, `id_usuario`) como cualitativas nominales.

---

## Apartado 3: Carga y Validación
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Restricciones`, `Autoverificación`
* **Objetivo:** Cargar los archivos procesados con rutas relativas y asegurar integridad automática mediante `assert`.
* **Prompt completo y literal:**
  > "Escribe una celda de carga en Python para notebooks/analytical_report.ipynb que importe pandas, numpy, matplotlib, seaborn y scipy.stats; cargue ../data/processed/movilidad_clima_consolidado.csv y ../data/processed/clima_demanda_clean.csv convirtiendo las columnas de fecha con parse_dates; muestre shape, dtypes e info(); y agregue aserciones assert para garantizar 0 nulos y unicidad de id_prestamo. No uses rutas absolutas."
* **Enlace a la evidencia:** `notebooks/analytical_report.ipynb` (Celda 3 — Momento 3) y commit `feat: add data dictionary and load processed data`.
* **Verificación y ajustes:** Ejecuté la celda y comprobé `(1366, 23)` para `df`, `(2000, 14)` para `df_clima`, 0 nulos y 0 duplicados.

---

## Apartado 4: Análisis Univariado
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Paso a paso`, `Contexto estructurado`, `Formato de salida`
* **Objetivo:** Calcular medidas de tendencia central, dispersión (rango, IQR) y tablas de frecuencias absolutas y relativas.
* **Prompt completo y literal:**
  > "Paso a paso: 1) Para las columnas cuantitativas ['duracion_minutos', 'bicicletas_disponibles_origen', 'temp_celsius', 'humidity', 'precipitacion_mm', 'total_rentals'] de df, calcula con describe() una tabla resumen añadiendo las columnas rango (max - min) e IQR (Q3 - Q1). 2) Para las cualitativas ['estacion_origen', 'estado_disponibilidad', 'franja_horaria', 'weather', 'nivel_lluvia', 'workingday'], imprime tablas con value_counts() y value_counts(normalize=True)*100 redondeado a 2 decimales."
* **Enlace a la evidencia:** `notebooks/analytical_report.ipynb` (Celda 6 — Momento 4) y commit `feat: add univariate analysis`.
* **Verificación y ajustes:** Validé manualmente la suma de porcentajes al 100 % en todas las variables cualitativas y contrasté la media (`17,90 min`) y mediana (`18,00 min`) de duración.

---

## Apartado 5: Análisis Bivariado y por Segmentos
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Encadenamiento de prompts`, `Paso a paso`, `Autoverificación`
* **Objetivo:** Calcular balance neto de estaciones, tabla dinámica estación × franja, correlaciones Pearson/Spearman, outliers IQR y prueba de hipótesis de profundización.
* **Prompt completo y literal:**
  > "Usando los resultados del análisis univariado anterior, genera el código para: 1) Calcular entradas, salidas y balance neto por estación; 2) Crear un pivot_table de la tasa porcentual de es_desabastecimiento por estacion_origen y franja_horaria; 3) Calcular correlaciones de Pearson y Spearman entre temp_celsius, humidity, precipitacion_mm y total_rentals en df_clima; 4) Evaluar el impacto de outliers 1.5*IQR comparando media con y sin atípicos; 5) Ejecutar una prueba t de Welch y U de Mann-Whitney comparando total_rentals en weather == 'Lluvia fuerte' frente al resto, reportando decisión con alfa = 0.05."
* **Enlace a la evidencia:** `notebooks/analytical_report.ipynb` (Celdas 8, 12, 16) y commit `feat: add bivariate and segment analysis`.
* **Verificación y ajustes:** Contrasté los resultados exactos: balance `-38` en Estadio, `+56` en Poblado, 79 outliers en `precipitacion_mm` (`media_con=1,19` vs. `media_sin=0,97`) y prueba de Welch ($t = -1,1931, p = 0,2351$), confirmando que no se rechaza $H_0$.

---

## Apartado 6: Visualización de Datos
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Rol`, `Restricciones`, `Refinamiento iterativo`
* **Objetivo:** Generar 6 visualizaciones de 5 tipos distintos acordes con EV08 y guardarlas a 300 DPI en `reports/figures/`.
* **Prompt inicial (Versión 1):**
  > "Crea gráficos con Matplotlib y Seaborn para duración de viajes (histograma con KDE), balance de estaciones (barras), disponibilidad por estación y demanda por clima (boxplots), desabastecimiento por estación y franja (heatmap), evolución horaria por tipo de día (líneas) y precipitación/temperatura vs demanda (dispersión). Guárdalos en ../reports/figures/ con nombres en inglés."
* **Prompt de refinamiento (Versión 2 — Refinamiento iterativo):**
  > "Al inspeccionar station_flow_balance.png la leyenda del panel izquierdo tapa parcialmente la etiqueta 394 de Parque Berrío. Ajusta ylim a (0, 505), ubica la leyenda en 'upper left' con frameon=True, agrega línea vertical de umbral crítico (<=3 bicis) en el boxplot y marca en rojo los outliers IQR de precipitación en el gráfico de dispersión."
* **Enlace a la evidencia:** `reports/figures/*.png` (6 archivos) y commit `feat: export report figures`.
* **Verificación y ajustes:** Abrí visualmente cada archivo PNG generado para verificar que no existiera solapamiento de etiquetas, que todos los ejes incluyeran unidades (minutos, °C, mm, unidades/h, %) y que los títulos fueran descriptivos.

---

## Apartado 7: Hallazgos y Recomendaciones
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Contexto estructurado`, `Restricciones`, `Autoverificación`
* **Objetivo:** Sintetizar hallazgos, respuesta a la pregunta principal, recomendaciones y limitaciones estrictamente sobre cifras ejecutadas.
* **Prompt completo y literal:**
  > "Con base únicamente en estas salidas reales de mi notebook [pegué tablas reales de Momento 4 y 5: 1.366 viajes, 15,23 % desabastecimiento, 22,99 % saturación, Estadio -38 y 17,13 %, Parque Berrío -30 y 18,18 % mañana, Poblado +56, Lluvia fuerte -6,53 % con p=0,2351, 79 outliers de precipitación], redacta: 1) respuesta en un párrafo a la pregunta principal; 2) 4 hallazgos clave con cifra y qué implica; 3) 3 recomendaciones accionables; 4) limitaciones reales incluyendo la no significancia estadística del clima. Restricción estricta: no inventes ninguna cifra fuera de los datos suministrados."
* **Enlace a la evidencia:** `notebooks/analytical_report.ipynb` (Celda 17 — Momento 6) y `reports/analytical_report.md` (Secciones 7, 8 y 9).
* **Verificación y ajustes:** Corregí manualmente un redondeo donde el borrador inicial citaba `0,98 mm` en lugar de `0,97 mm` (+22,7 %) al contrastarlo con la salida exacta de Python (`media_sin=0.97`).

---

## Apartado 8: Redacción del Informe Analítico
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Formato de salida`, `Rol`, `Restricciones`
* **Objetivo:** Estructurar el informe técnico completo en Markdown y PDF aplicando los 10 apartados obligatorios y citación APA 7.ª edición.
* **Prompt completo y literal:**
  > "Actúa como editor académico experto en normas APA 7.ª edición. Convierte los resultados verificados de analytical_report.ipynb en un informe analítico en reports/analytical_report.md y su versión PDF en reports/analytical_report.pdf con exactamente los 10 apartados: Portada, Resumen ejecutivo (máx. media página), Contexto y pregunta, Datos, Metodología e IA, Resultados con las 6 figuras incrustadas y tituladas, Respuesta y hallazgos, Recomendaciones, Limitaciones y Referencias reales en APA 7.ª edición (incluyendo la cita de Google Gemini)."
* **Enlace a la evidencia:** `reports/analytical_report.md`, `reports/analytical_report.pdf` y commit `docs: add analytical report`.
* **Verificación y ajustes:** Verifiqué que todas las referencias (APA 2020, Few 2012, Knaflic 2015, McKinney 2022, Triola 2018, Virtanen et al. 2020, Waskom 2021, Wilke 2019 y Google 2026) fueran reales y que las 6 imágenes se renderizaran correctamente en el PDF.

---

## Apartado 9: Versionamiento y Documentación (`README.md`)
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Contexto estructurado`, `Formato de salida`
* **Objetivo:** Actualizar `README.md` con resultados, figuras embebidas y enlace a `prompts.md`, y definir la secuencia exacta de Gitflow hasta el tag `v1.0.0`.
* **Prompt completo y literal:**
  > "Actualiza README.md para proyecto-ciencia-datos incluyendo: descripción y pregunta analítica, resumen de resultados incrustando station_flow_balance.png y shortage_heatmap_station_time.png, árbol de carpetas actualizado (incluyendo prompts.md y reports/figures/), instrucciones reproducibles y enlace directo a prompts.md. Además, dame los comandos exactos de Git para hacer los 8 commits mínimos en feature/analytical-report, fusionar a develop, fusionar a main y crear la etiqueta v1.0.0."
* **Enlace a la evidencia:** `README.md` y commit `docs: update README with results and run instructions`.
* **Verificación y ajustes:** Comprobé las rutas relativas de las imágenes en Markdown (`reports/figures/...`) y validé los nombres exactos de los 8 commits exigidos por la guía.

---

## Apartado 10: Sustentación
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Rol`, `Restricciones`, `Formato de salida`
* **Objetivo:** Preparar una presentación de 7 diapositivas (8–10 minutos) que integre 3 gráficas clave, resultados verificados y un ejemplo real de refinamiento de prompts.
* **Prompt completo y literal:**
  > "Actúa como mentor de comunicación ejecutiva en analítica de datos. Diseña el guion y contenido de 7 diapositivas para sustentar mi proyecto en 8 a 10 minutos: 1) Portada; 2) Problema, pregunta y subpreguntas; 3) Datos y preparación; 4) Balance de estaciones y mapa de calor (incrustando las PNG reales); 5) Evolución horaria, clima y prueba de hipótesis; 6) Respuesta, hallazgos, recomendaciones y limitaciones; 7) Ejemplo real de la bitácora (prompt inicial vs. refinado vs. verificación del error de Seaborn). Incluye notas del orador concisas."
* **Enlace a la evidencia:** `Presentacion_EV09_Sustentacion_Proyecto_Final.pptx`.
* **Verificación y ajustes:** Revisé que los tiempos por lámina sumen ~9 minutos y practiqué la explicación de las fórmulas estadísticas ($t$ de Welch, IQR) y del código generado.

---

## Apartado 11: Depuración de Errores
* **Herramienta y Modelo:** Google Gemini (2026)
* **Técnicas aplicadas:** `Refinamiento iterativo`, `Autoverificación`, `Restricciones`
* **Objetivo:** Resolver el `TypeError` ocurrido al ejecutar `sns.boxplot(..., hue=..., legend=False)` en la celda de la Figura 3.
* **Prompt completo y literal:**
  > "Al ejecutar el código del boxplot en mi entorno con Seaborn 0.12 recibí este error exacto: `TypeError: Axes.boxplot() got an unexpected keyword argument 'legend'`. Corrige únicamente la llamada a sns.boxplot para que funcione sin errores de compatibilidad en Seaborn 0.12 y 0.13 manteniendo el orden de categorías y la paleta de colores."
* **Enlace a la evidencia:** `notebooks/analytical_report.ipynb` (Celda 10 — Figura 3) y commit `feat: export report figures`.
* **Verificación y ajustes:** Apliqué la corrección (eliminación del parámetro `legend=False` incompatible con Seaborn 0.12), re-ejecuté todo el cuaderno desde cero y confirmé la generación limpia de `availability_by_station_boxplot.png`.

---

## Sección 12: Cierre de la Bitácora

### 12.1 Matriz de Técnicas de Ingeniería de Prompts Utilizadas (9 técnicas distintas)

| Apartado | Rol | Contexto estructurado | Formato de salida | Restricciones | Few-shot | Paso a paso | Encadenamiento | Refinamiento iterativo | Autoverificación |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1. Planteamiento | X | X | X | X | | | | | |
| 2. Diccionario de datos | | X | X | | X | | | | |
| 3. Carga y validación | | | | X | | | | | X |
| 4. Análisis univariado | | X | X | | | X | | | |
| 5. Análisis bivariado | | | | | | X | X | | X |
| 6. Visualización | X | | | X | | | | X | |
| 7. Hallazgos | | X | | X | | | | | X |
| 8. Informe analítico | X | | X | X | | | | | |
| 9. Versionamiento y README | | X | X | | | | | | |
| 10. Sustentación | X | | X | X | | | | | |
| 11. Depuración | | | | X | | | | X | X |
| **Total apartados** | **4** | **5** | **6** | **7** | **1** | **2** | **1** | **2** | **4** |

### 12.2 Errores de la IA Detectados y Corregidos por el Aprendiz
1. **Incompatibilidad de versión en Seaborn (`Apartado 6 / 11`):** El código inicial propuso `sns.boxplot(..., hue=..., legend=False)`, parámetro introducido recién en Seaborn 0.13 que generó `TypeError: Axes.boxplot() got an unexpected keyword argument 'legend'` al ejecutarse en el entorno local. Se corrigió tras ejecutar y probar la celda.
2. **Solapamiento visual de leyenda (`Apartado 6`):** En la primera versión de `station_flow_balance.png`, la leyenda del panel izquierdo cubría parcialmente el valor `394` de Parque Berrío. Se detectó al inspeccionar visualmente el PNG y se ajustó `ylim(0, 505)` con etiqueta desplazada.
3. **Imprecisión de redondeo en texto narrativo (`Apartado 7`):** En un borrador preliminar de conclusiones se citó la media sin outliers de precipitación como `0,98 mm` (+21,4 %), mientras la salida verificada de Pandas arrojó `0,97 mm` (+22,7 %). Se corrigió tanto en el Notebook como en el informe final.

### 12.3 Reflexión Final sobre el Uso de la IA en Ciencia de Datos
El uso sistemático de técnicas de ingeniería de prompts aceleró notablemente la escritura de código en Pandas/Seaborn, la estructuración estadística y la redacción bajo normas APA 7.ª edición. No obstante, la experiencia comprobó que **la IA no sustituye el criterio ni la verificación técnica del analista**: entregar prompts vagos (zero-shot) produce código genérico inútil, y aceptar salidas sin ejecutarlas habría dejado errores reales de librería (`Seaborn`), solapamientos en gráficas y discrepancias decimales. Cuando se suministran contexto exacto, restricciones claras y cifras verificadas, el asistente actúa como un multiplicador de productividad y rigor técnico.

### 12.4 Declaración de Uso Responsable de Inteligencia Artificial
Yo, **Juan Pablo Vélez Arroyave**, declaro que utilicé **Google Gemini** exclusivamente como herramienta de apoyo técnico y redacción asistida en el desarrollo de esta evidencia (`GA1-220501094-01-AA1-EV09`). Todo el código entregado fue ejecutado y depurado de forma reproducible, todas las cifras presentadas en el informe coinciden exactamente con las salidas del cuaderno `notebooks/analytical_report.ipynb`, todas las referencias bibliográficas fueron verificadas, no se compartieron datos personales ni confidenciales con el asistente de IA y asumo plena responsabilidad sobre el contenido, los resultados y su sustentación oral.
