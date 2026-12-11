# Conclusiones

1. **Sobre el objetivo general.** Se evaluó y comparó el modelo fundacional TimesFM 2.5 y el modelo estadístico ARIMA_PLUS para anticipar desviaciones del SLA en una operación de call center, bajo un diseño de evaluación idéntico para ambos (126 ventanas, horizonte de 7 días, 882 días evaluados) y con contraste estadístico de las diferencias.

2. **El modelo fundacional fue el más preciso.** TimesFM, aplicado sin reentrenamiento, obtuvo el menor error de pronóstico (MAE de 11,75 pp) y superó de forma estadísticamente significativa tanto a ARIMA_PLUS (12,53 pp) como a la media móvil de siete días (12,36 pp), según la prueba de Diebold-Mariano (p < 0,01).

3. **La ventaja es real, pero moderada.** Frente a la referencia simple más exigente, la mejora de TimesFM fue del 4,9%. ARIMA_PLUS no logró superar significativamente a la media móvil. En series diarias ruidosas como el nivel de servicio, las reglas simples son una referencia que todo modelo debe superar para justificar su uso.

4. **TimesFM cuantifica mejor la incertidumbre.** Su intervalo de predicción del 80% contuvo el valor real en el 77,4% de los días, frente al 62,2% de ARIMA_PLUS. Un intervalo bien calibrado es necesario para que las alertas basadas en el pronóstico sean confiables.

5. **El semáforo de alertas es clave para anticipar desviaciones.** Con un umbral de alerta igual a la meta (70%), todos los modelos tuvieron un desempeño similar. Con la banda preventiva de 5 pp, TimesFM anticipó el 87,5% de las desviaciones con un F1 de 74,3%, el mejor de todos los modelos. La definición de la desviación (meta 70/20) y de la banda preventiva es tan importante como la elección del modelo.

6. **Los choques abruptos no son anticipables solo con la historia de la serie.** Ningún modelo anticipó el inicio de los episodios de crisis. Una vez iniciados, ARIMA_PLUS se ajustó mejor gracias a su detección de cambios de nivel, mientras que TimesFM fue más preciso en la operación normal.

7. **Viabilidad práctica.** TimesFM es una alternativa viable para un sistema de alerta temprana del SLA en operaciones BPO: no requiere entrenamiento por serie, produce intervalos bien calibrados y, combinado con el semáforo propuesto, anticipa la mayoría de las desviaciones con una semana de antelación. Su desempeño puede mejorar al incorporar variables operativas como el volumen pronosticado y el personal programado.

8. **Reproducibilidad.** Todo el proceso (preparación de datos, análisis exploratorio, pronósticos y comparación) quedó documentado en notebooks ejecutables en Google Colab y en este repositorio, con datos de licencia abierta, lo que permite verificar y replicar los resultados.
