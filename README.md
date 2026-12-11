# Evaluación del modelo fundacional TimesFM y del modelo estadístico ARIMA_PLUS para anticipar desviaciones del SLA en operaciones BPO

Proyecto aplicado · Universidad Nacional Abierta y a Distancia (UNAD)

## Objetivo

Comparar el desempeño del modelo fundacional para series temporales **TimesFM** (aprendizaje profundo basado en Transformers) y del modelo estadístico **ARIMA_PLUS** (BigQuery ML) para anticipar desviaciones del nivel de servicio (SLA) en una operación de call center, como caso representativo de operaciones BPO.

## Datos

| Elemento | Detalle |
|---|---|
| Fuente | *Call Center Data – Call Center Daily Performance* ([Kaggle](https://www.kaggle.com/datasets/satvicoder/call-center-data)), publicado por satvicoder |
| Licencia | CC0: Public Domain |
| Granularidad | Diaria, 1.251 días consecutivos |
| Variables originales | Llamadas entrantes, contestadas, abandonadas, tasa de respuesta, velocidad de respuesta (ASA), duración promedio de conversación, tiempo de espera y nivel de servicio (20 s) |

### Variables derivadas

| Variable | Cálculo |
|---|---|
| `tasa_abandono` | abandonadas ÷ entrantes × 100 |
| `carga_horas_conversacion` | contestadas × duración promedio ÷ 3600 |
| `intensidad_erlang` | entrantes × duración promedio ÷ (horas de operación × 3600) |
| `agentes_requeridos_erlang_c` | mínimo de agentes para cumplir 80/20 según Erlang C (referencia clásica de dimensionamiento; variable descriptiva, no se usa en los modelos) |
| `fecha_sintetica` | fecha consecutiva asignada a cada día (ver supuestos) |

## Estructura del repositorio

```
proyecto-grado/
├── data/
│   ├── raw/           # Base original de Kaggle
│   └── processed/     # Base preparada para el modelado
├── notebooks/         # Notebooks de Google Colab
├── results/           # Pronósticos, métricas y gráficas
└── docs/              # Resumen, resultados, discusión y conclusiones
```

## Cómo reproducir

No se requiere instalar nada. Cada notebook se abre en Google Colab con un clic y lee los datos directamente de este repositorio.

| Notebook | Descripción | Abrir |
|---|---|---|
| `01_preparacion_datos.ipynb` | Transforma la base original en la base preparada (formatos, variables derivadas, Erlang C, fecha sintética) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/martincaicedo08/proyecto-grado/blob/main/notebooks/01_preparacion_datos.ipynb) |
| `02_analisis_exploratorio.ipynb` | Estadística descriptiva, ciclo semanal, cumplimiento del SLA, correlaciones, estacionariedad | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/martincaicedo08/proyecto-grado/blob/main/notebooks/02_analisis_exploratorio.ipynb) |
| `03_pronostico_timesfm.ipynb` | Pronóstico con el modelo fundacional TimesFM 2.5 (backtesting de 126 ventanas, horizonte 7 días) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/martincaicedo08/proyecto-grado/blob/main/notebooks/03_pronostico_timesfm.ipynb) |
| `04_pronostico_arima_plus.ipynb` | Pronóstico con el modelo estadístico ARIMA_PLUS en BigQuery ML (mismas 126 ventanas) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/martincaicedo08/proyecto-grado/blob/main/notebooks/04_pronostico_arima_plus.ipynb) |
| `05_comparacion_modelos.ipynb` | Comparación de TimesFM, ARIMA_PLUS y modelos de referencia: métricas, prueba de Diebold-Mariano, detección de desviaciones y crisis | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/martincaicedo08/proyecto-grado/blob/main/notebooks/05_comparacion_modelos.ipynb) |

**Pasos:**
1. Hacer clic en el botón **Open in Colab** del notebook.
2. En Colab: *Entorno de ejecución → Ejecutar todas* (si aparece una advertencia, elegir *Ejecutar de todas formas*).
3. Los notebooks siguen el orden 01 → 05. Cada uno lee sus entradas desde este repositorio, por lo que también pueden ejecutarse por separado.

**Requisitos particulares:**
- `03`: se recomienda GPU en Colab (*Entorno de ejecución → Cambiar tipo de entorno de ejecución → T4 GPU*).
- `04`: requiere un proyecto de Google Cloud con BigQuery (funciona en el sandbox gratuito, sin tarjeta). Cambiar la variable `PROYECTO` por el ID del proyecto propio.

## Diseño de la evaluación

- **Variable objetivo:** nivel de servicio diario (% de llamadas contestadas en 20 s).
- **Desviación del SLA:** día con nivel de servicio < 70% (meta 70/20).
- **Semáforo de alertas:** verde ≥ 75%, amarilla 70–75% (alerta preventiva), roja < 70%. Sensibilidad con banda de 10 pp (amarilla 70–80%).
- **Backtesting con origen móvil:** 126 ventanas, horizonte de 7 días, 882 días evaluados (mismas ventanas para todos los modelos).
- **Modelos de referencia:** media móvil de 7 días, último valor y mismo día de la semana anterior.

## Resultados principales

| Modelo | MAE (pp) | RMSE (pp) | Cobertura intervalo 80% | F1 detección (banda 5 pp) |
|---|---|---|---|---|
| **TimesFM 2.5** | **11,75** | **15,97** | **77,4%** | **74,3%** |
| ARIMA_PLUS | 12,53 | 16,77 | 62,2% | 71,6% |
| Media móvil 7 días | 12,36 | 16,89 | — | 72,3% |

- TimesFM supera significativamente a ARIMA_PLUS y a la media móvil (prueba de Diebold-Mariano, p < 0,01).
- ARIMA_PLUS no presenta diferencia significativa frente a la media móvil de 7 días.
- Ningún modelo anticipa el inicio de choques abruptos; ARIMA_PLUS se ajusta más rápido dentro de las crisis.

Detalle completo en `notebooks/05_comparacion_modelos.ipynb` y en la carpeta `results/`.

## Documentos del proyecto

| Documento | Contenido |
|---|---|
| [📄 Resumen](docs/01_resumen.md) | Resumen y *abstract* del proyecto, con palabras clave |
| [📊 Resultados](docs/02_resultados.md) | Precisión del pronóstico, prueba de Diebold-Mariano, calibración, detección de desviaciones y crisis |
| [💬 Discusión](docs/03_discusion.md) | Interpretación de los resultados, implicaciones para la operación, limitaciones y trabajo futuro |
| [✅ Conclusiones](docs/04_conclusiones.md) | Conclusiones del proyecto frente al objetivo |

## Supuestos y limitaciones

- **Fecha sintética:** la base original no incluye fechas. Se verificó que las filas corresponden a días consecutivos por un ciclo semanal estable (un día de bajo volumen cada 7 filas). Se asignaron fechas desde el 2022-01-05; **no corresponden a fechas reales**.
- **Erlang C:** se asumió un horario de 10 h de operación por día y llegadas uniformes dentro del día; al no capturar los picos horarios, la estimación tiende a subestimar los agentes necesarios. Erlang C no modela abandonos.
- **AHT:** la base solo incluye duración promedio de conversación, que se usa como aproximación del tiempo medio de atención (no incluye espera en línea ni trabajo posterior a la llamada).

## Herramientas

Python · pandas · NumPy · SciPy · statsmodels · matplotlib · Google Colab · TimesFM 2.5 · BigQuery ML (ARIMA_PLUS)

## Licencia

Código bajo licencia MIT. Los datos conservan su licencia original (CC0).
