# 🚲 Urban Bike Sharing Demand & Availability Analysis (`proyecto-ciencia-datos`) — v1.0.0

**Evidencia Final:** GA1-220501094-01-AA1-EV09 — Proyecto final: informe analítico con apoyo de inteligencia artificial  
**Programa de Formación:** Tecnólogo en Análisis y Desarrollo de Software (ADSO) — SENA (Código 228118)  
**Aprendiz:** Juan Pablo Vélez Arroyave  
**Bitácora de Ingeniería de Prompts:** [Consultar `prompts.md`](prompts.md)  
**Informe Analítico Completo:** [Versión Markdown](reports/analytical_report.md) | [Versión PDF (APA 7.ª ed.)](reports/analytical_report.pdf)

---

## 1. Descripción del Proyecto y Pregunta Analítica
Este proyecto completa el ciclo integral de analítica de datos (EV02 → EV09) sobre la operación de sistemas urbanos de bicicletas compartidas, integrando registros de préstamos por estación con series meteorológicas horarias para diagnosticar cuellos de botella de inventario.

> **Pregunta analítica principal:** *¿Cuáles son los factores temporales (franja horaria y día de la semana) y climatológicos (precipitación y temperatura) que determinan los picos de desabastecimiento y saturación en las estaciones de bicicletas públicas en zonas de alta congestión urbana?*

---

## 2. Resumen de Resultados Clave

Tras analizar **1.366 préstamos limpios** integrados con **2.000 horas de registros climáticos** (0 nulos, 100 % cobertura horaria):
* **Condición operativa global:** `61,79 %` operación normal, `22,99 %` alta ocupación/saturación (`> 18` bicis) y **`15,23 %` desabastecimiento crítico** (`<= 3` bicis).
* **Asimetría espacial de flujo (Entradas − Salidas):** **Estación Estadio (`-38`; 17,13 % de alerta)** y **Parque Berrío (`-30`; 18,18 % en mañana)** operan en déficit recurrente, mientras **Estación Poblado (`+56`)** y **Universidad (`+12`)** acumulan excedentes.
* **Clima y prueba de hipótesis:** Bajo **Lluvia fuerte** la demanda cae descriptivamente un **-6,53 %** (212,90 vs. 227,77 alquileres/h), pero sin significancia estadística en la muestra actual (Welch $t = -1,1931, p = 0,2351$), confirmando que el principal factor accionable es el **rebalanceo programado por estación y franja horaria**.

### Visualizaciones Destacadas

![Balance de Flujo por Estación](reports/figures/station_flow_balance.png)

![Mapa de Calor de Desabastecimiento por Estación y Franja Horaria](reports/figures/shortage_heatmap_station_time.png)

---

## 3. Estructura del Repositorio (`v1.0.0`)

```text
proyecto-ciencia-datos/
├── README.md                                  # Descripción, resultados, ejecución y enlace a bitácora
├── prompts.md                                 # Bitácora completa de prompts (11 apartados + Sección 12)
├── .gitignore
├── requirements.txt                           # pandas, numpy, matplotlib, seaborn, scipy, pyarrow, jupyter
├── data/
│   ├── raw/                                   # Datasets originales sin modificar (EV05)
│   │   ├── prestamos_bicicletas_colombia.csv
│   │   └── bike_sharing_demand_kaggle.csv
│   └── processed/                             # Datasets limpios y estructurados (EV07)
│       ├── prestamos_clean.csv
│       ├── clima_demanda_clean.csv
│       ├── movilidad_clima_consolidado.csv
│       └── resumen_estacion_clima.csv
├── docs/
│   └── ai_conversations/                      # Respaldo complementario de sesiones con IA
├── notebooks/
│   ├── data_quality.ipynb                     # EV05 — Diagnóstico inicial de calidad
│   ├── data_preparation.ipynb                 # EV07 — Pipeline de limpieza con .pipe() y merge
│   └── analytical_report.ipynb                # EV09 — Análisis univariado, bivariado, gráficos e hipótesis
└── reports/
    ├── data_quality.md                        # Informe de diagnóstico y limpieza
    ├── analytical_report.md                   # Informe analítico final (10 apartados, APA 7.ª ed.)
    ├── analytical_report.pdf                  # Versión PDF exportada con figuras incrustadas
    └── figures/                               # 6 visualizaciones en alta resolución (300 DPI)
        ├── trip_duration_distribution.png
        ├── station_flow_balance.png
        ├── availability_by_station_boxplot.png
        ├── shortage_heatmap_station_time.png
        ├── hourly_rentals_trend.png
        └── precipitation_vs_rentals_scatter.png
```

---

## 4. Instrucciones para Reproducir el Análisis

```bash
# 1. Clonar el repositorio y entrar a la carpeta
git clone https://github.com/JuanPabloVelezArroyave/proyecto-ciencia-datos.git
cd proyecto-ciencia-datos

# 2. Crear y activar el entorno virtual
python -m venv venv
# En Windows:
venv\Scripts\activate
# En Linux/Mac:
source venv/bin/activate

# 3. Instalar todas las dependencias
pip install -r requirements.txt

# 4. Ejecutar el cuaderno analítico final
jupyter notebook notebooks/analytical_report.ipynb
```

---

## 5. Uso Responsable de Inteligencia Artificial
El proceso completo de ingeniería de prompts aplicado en los 11 apartados del proyecto —incluyendo 9 técnicas distintas, errores de IA detectados y corregidos, reflexión final y declaración de uso responsable— se encuentra documentado en **[`prompts.md`](prompts.md)**.
