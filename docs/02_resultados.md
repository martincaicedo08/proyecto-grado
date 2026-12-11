# Resultados

## Diseño de la evaluación

Los dos modelos se evaluaron con validación de origen móvil (*rolling-origin backtesting*). Desde cada origen, el modelo dispuso únicamente de la historia observada hasta ese día (máximo 1.024 días) y pronosticó los siete días siguientes; luego el origen avanzó siete días. El diseño produjo 126 ventanas y 882 días evaluados, entre enero de 2023 y junio de 2025, y fue idéntico para ambos modelos. TimesFM 2.5 se aplicó sin reentrenamiento (*zero-shot*). ARIMA_PLUS se entrenó de forma independiente en cada ventana, con selección automática de órdenes mediante auto.ARIMA.

Como referencia se incluyeron tres modelos simples, calculados solo con la información disponible en cada origen: el último valor observado, el valor del mismo día de la semana anterior y la media móvil de los últimos siete días. En el periodo evaluado, 417 de los 882 días (47,3%) presentaron una desviación del SLA, es decir, un nivel de servicio inferior al 70%.

## Precisión del pronóstico

**Tabla 1.** *Error de pronóstico en el periodo de prueba (882 días)*

| Modelo | MAE (pp) | RMSE (pp) | Sesgo (pp) | Mejora del MAE frente a la media móvil |
|---|---|---|---|---|
| TimesFM 2.5 | **11,75** | **15,97** | +1,36 | **+4,9%** |
| Media móvil 7 días | 12,36 | 16,89 | −0,21 | — |
| ARIMA_PLUS | 12,53 | 16,77 | −0,17 | −1,4% |
| Último valor | 13,57 | 18,41 | −0,01 | −9,8% |
| Mismo día semana anterior | 14,92 | 19,60 | −0,21 | −20,8% |

TimesFM obtuvo el menor error absoluto medio (11,75 puntos porcentuales) y el menor RMSE de todos los modelos evaluados, y tuvo un error menor que ARIMA_PLUS en el 55,4% de los días. ARIMA_PLUS presentó un sesgo prácticamente nulo, pero su MAE (12,53 pp) fue ligeramente superior al de la media móvil de siete días (12,36 pp). La media móvil resultó ser la referencia simple más exigente, por encima de repetir el último valor o el valor de la semana anterior.

Para determinar si las diferencias eran estadísticamente significativas se aplicó la prueba de Diebold-Mariano, con un estimador de varianza robusto a la autocorrelación (Newey-West, seis rezagos), dado que los pronósticos de una misma ventana están correlacionados.

**Tabla 2.** *Prueba de Diebold-Mariano (α = 0,05)*

| Comparación | Pérdida | Estadístico DM | p-valor | Conclusión |
|---|---|---|---|---|
| TimesFM vs ARIMA_PLUS | Absoluta | −3,61 | 0,0003 | TimesFM es mejor |
| TimesFM vs ARIMA_PLUS | Cuadrática | −2,85 | 0,0044 | TimesFM es mejor |
| TimesFM vs media móvil 7 días | Absoluta | −2,70 | 0,0070 | TimesFM es mejor |
| TimesFM vs media móvil 7 días | Cuadrática | −3,07 | 0,0021 | TimesFM es mejor |
| ARIMA_PLUS vs media móvil 7 días | Absoluta | 0,75 | 0,4505 | Sin diferencia significativa |
| ARIMA_PLUS vs media móvil 7 días | Cuadrática | −0,43 | 0,6652 | Sin diferencia significativa |

La superioridad de TimesFM sobre ARIMA_PLUS y sobre la media móvil fue significativa con ambas funciones de pérdida. En cambio, no se encontró diferencia significativa entre ARIMA_PLUS y la media móvil de siete días.

## Error según el horizonte y el periodo

![Error absoluto medio por horizonte](../results/13_comparacion_mae_horizonte.png)

*Figura 1. Error absoluto medio por horizonte de pronóstico.*

El error de ambos modelos creció con el horizonte de pronóstico: el de TimesFM pasó de 9,47 pp a un día a 12,89 pp a siete días, y el de ARIMA_PLUS de 10,32 pp a 12,94 pp. TimesFM tuvo un error menor en los siete horizontes, aunque la ventaja se reduce a siete días. El aumento del error en el horizonte 4 no obedece a la distancia del pronóstico: por el diseño de las ventanas, ese horizonte coincide siempre con el día de bajo volumen, en el que el nivel de servicio es más volátil.

Por año, TimesFM también mantuvo el menor error: 11,20 pp en 2023, 14,08 pp en 2024 y 7,53 pp en 2025. Los valores de ARIMA_PLUS fueron 12,13, 14,72 y 8,29 pp, respectivamente. El año con mayor error para todos los modelos fue 2024, que concentró dos de los tres episodios de crisis y el mayor porcentaje de días en desviación (59,0%).

## Calibración de la incertidumbre

Además del valor puntual, ambos modelos generan un intervalo de predicción del 80%. Si el intervalo está bien calibrado, el valor real debería quedar dentro de él cerca del 80% de las veces. En el intervalo de TimesFM el valor real cayó dentro del 77,4% de los días, cifra cercana a lo esperado; en el de ARIMA_PLUS, solo dentro del 62,2%. El intervalo de ARIMA_PLUS es más estrecho (25,5 pp de ancho promedio, frente a 34,9 pp en TimesFM), lo que indica que el modelo subestima la incertidumbre del pronóstico.

## Capacidad de anticipar desviaciones del SLA

Se evaluó la capacidad de cada modelo para emitir alertas sobre días que efectivamente terminaron en desviación (nivel de servicio < 70%), con tres criterios de alerta: sin banda (pronóstico < 70%), banda preventiva de 5 pp (pronóstico < 75%) y banda de 10 pp (pronóstico < 80%).

**Tabla 3.** *Detección de desviaciones del SLA (precisión / sensibilidad / F1, en %)*

| Modelo | Sin banda (< 70%) | Banda 5 pp (< 75%) | Banda 10 pp (< 80%) |
|---|---|---|---|
| TimesFM 2.5 | 68,5 / 72,4 / 70,4 | 64,6 / **87,5** / **74,3** | 60,6 / 93,3 / 73,5 |
| ARIMA_PLUS | 67,8 / 74,8 / 71,2 | 62,2 / 84,4 / 71,6 | 59,4 / 92,6 / 72,4 |
| Media móvil 7 días | 67,6 / 76,0 / 71,6 | 63,0 / 84,7 / 72,3 | 60,4 / 94,2 / 73,6 |

![Detección de desviaciones](../results/14_comparacion_deteccion.png)

*Figura 2. F1 y sensibilidad en la detección de desviaciones según el criterio de alerta.*

Sin banda, los modelos tuvieron un desempeño similar (F1 entre 70,4% y 71,6%), incluida la media móvil. La diferencia apareció al incorporar la banda preventiva de 5 pp: con ella, TimesFM alcanzó el mayor F1 (74,3%) y anticipó el 87,5% de las desviaciones reales. Solo 52 desviaciones no fueron anticipadas, frente a 65 de ARIMA_PLUS. Con la banda de 10 pp la sensibilidad de todos los modelos superó el 92%, pero a costa de más falsas alarmas, y los F1 volvieron a igualarse.

## Comportamiento en episodios de crisis

![Episodios de crisis](../results/15_comparacion_crisis.png)

*Figura 3. Pronósticos de TimesFM y ARIMA_PLUS durante los episodios de crisis de 2023 y 2024.*

El periodo de prueba incluyó 27 días críticos, con nivel de servicio inferior al 20%, concentrados en tres episodios. Ninguno de los modelos anticipó el inicio de estos episodios. Por ejemplo, el 20 de noviembre de 2023 (fecha sintética) el nivel de servicio cayó a 3,8%, mientras que TimesFM pronosticaba 82,2% y ARIMA_PLUS 84,2%.

Una vez iniciada la crisis, los dos modelos se ajustaron en la ventana siguiente, pero con comportamientos distintos. En los días críticos, ARIMA_PLUS tuvo un error menor que TimesFM (32,8 frente a 38,6 pp), mientras que en los días normales la relación se invirtió (11,9 frente a 10,9 pp). La regla de repetir el último valor fue la de menor error en los días críticos (26,1 pp), lo que refleja la persistencia de las crisis una vez iniciadas.

## Configuración seleccionada por ARIMA_PLUS

En las 126 ventanas, auto.ARIMA seleccionó un modelo ARIMA(1,1,1) en 98 casos y ARIMA(0,1,2) en 28. Detectó estacionalidad semanal en todas las ventanas, cambios de nivel en 95 y deriva en 4, y aplicó limpieza de picos y caídas en todas. Esta configuración es coherente con el análisis exploratorio: una serie persistente, con ciclo semanal y cambios de nivel asociados a los episodios de crisis.

---

*Fuente de las cifras: [`notebooks/05_comparacion_modelos.ipynb`](../notebooks/05_comparacion_modelos.ipynb) y archivos de la carpeta [`results/`](../results/).*
