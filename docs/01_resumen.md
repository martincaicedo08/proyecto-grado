# Resumen

El cumplimiento del nivel de servicio (SLA) es uno de los principales indicadores contractuales en las operaciones de *Business Process Outsourcing* (BPO), y su incumplimiento suele detectarse cuando ya no hay margen para corregirlo. Este proyecto evaluó la capacidad del modelo fundacional para series temporales TimesFM 2.5 y del modelo estadístico ARIMA_PLUS de BigQuery ML para anticipar desviaciones del SLA en una operación de call center, usando una base pública de 1.251 días de operación.

Se definió como desviación todo día con un nivel de servicio inferior al 70% (meta 70/20) y se propuso un semáforo de alertas con una banda preventiva de 5 puntos porcentuales. Los modelos se compararon mediante validación con origen móvil (126 ventanas, horizonte de 7 días y 882 días evaluados), junto con tres modelos de referencia simples, y las diferencias se contrastaron con la prueba de Diebold-Mariano.

TimesFM, aplicado sin reentrenamiento, obtuvo el menor error (MAE de 11,75 pp frente a 12,53 pp de ARIMA_PLUS y 12,36 pp de la media móvil de 7 días), con diferencias estadísticamente significativas (p < 0,01), y un intervalo de predicción mejor calibrado (cobertura de 77,4% frente a 62,2%). ARIMA_PLUS no superó significativamente a la media móvil. Con la banda preventiva, TimesFM anticipó el 87,5% de las desviaciones con un F1 de 74,3%. Ningún modelo anticipó el inicio de los episodios de crisis.

Se concluye que TimesFM es una alternativa viable para un sistema de alerta temprana del SLA, y que la incorporación de variables operativas externas es la principal línea de mejora.

**Palabras clave:** nivel de servicio, SLA, BPO, call center, pronóstico de series temporales, modelo fundacional, TimesFM, ARIMA_PLUS, BigQuery ML, alerta temprana.

---

# Abstract

Service level (SLA) compliance is one of the main contractual indicators in Business Process Outsourcing (BPO) operations, and breaches are usually detected when there is no longer room to correct them. This project evaluated the ability of the time series foundation model TimesFM 2.5 and the statistical model ARIMA_PLUS from BigQuery ML to anticipate SLA deviations in a call center operation, using a public dataset covering 1,251 days of operation.

A deviation was defined as any day with a service level below 70% (70/20 target), and an alert scheme with a 5-percentage-point preventive band was proposed. The models were compared through rolling-origin backtesting (126 windows, 7-day horizon, 882 evaluated days) together with three simple baseline models, and differences were tested with the Diebold-Mariano test.

TimesFM, applied zero-shot, achieved the lowest error (MAE of 11.75 pp versus 12.53 pp for ARIMA_PLUS and 12.36 pp for the 7-day moving average), with statistically significant differences (p < 0.01), and a better-calibrated prediction interval (77.4% versus 62.2% coverage). ARIMA_PLUS did not significantly outperform the moving average. With the preventive band, TimesFM anticipated 87.5% of deviations with an F1 score of 74.3%. No model anticipated the onset of crisis episodes.

TimesFM is a viable alternative for an SLA early-warning system, and incorporating external operational variables is the main avenue for improvement.

**Keywords:** service level, SLA, BPO, call center, time series forecasting, foundation model, TimesFM, ARIMA_PLUS, BigQuery ML, early warning.
