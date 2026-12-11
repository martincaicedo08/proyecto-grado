# Discusión

## Desempeño de los modelos

Los resultados indican que el modelo fundacional TimesFM, aplicado sin reentrenamiento, pronosticó el nivel de servicio con mayor precisión que el modelo estadístico ARIMA_PLUS, y que la diferencia es estadísticamente significativa. Esto es consistente con la evidencia revisada en el estado del arte del proyecto sobre modelos fundacionales para series temporales, que muestran un desempeño competitivo o superior al de métodos estadísticos ajustados a cada serie.

Sin embargo, la magnitud de la mejora es moderada: frente a la media móvil de siete días, TimesFM reduce el error en un 4,9%. El hallazgo de que una regla simple sea difícil de superar es frecuente en series diarias ruidosas, y refuerza la importancia de incluir modelos de referencia en evaluaciones de este tipo. Sin ellos, el error absoluto de un modelo no permite juzgar si aporta valor.

## El caso de ARIMA_PLUS

El modelo estadístico automático no superó a la media móvil. Una posible explicación es que el nivel de servicio diario se comporta en gran medida como un proceso persistente con ruido alto, en el que la estructura que ARIMA puede capturar (dependencia de corto plazo y estacionalidad semanal débil) aporta poco más allá de un promedio reciente.

Por otro lado, su capacidad para detectar cambios de nivel le dio ventaja durante las crisis. Su principal debilidad fue la calibración: un intervalo de predicción demasiado estrecho transmite una seguridad que el modelo no tiene, lo cual es problemático cuando el pronóstico se usa para tomar decisiones operativas.

## Implicaciones para la operación

El resultado más relevante para la gestión de una operación BPO es el papel de la banda preventiva. Usado solo como clasificador de cumplimiento (alerta si el pronóstico es < 70%), ningún modelo se diferenció de las reglas simples. Al incorporar una zona amarilla de alerta preventiva (70–75%), TimesFM anticipó casi nueve de cada diez desviaciones con una semana de antelación.

En la práctica, una falsa alarma implica preparar un refuerzo que no se necesitó, mientras que una desviación no anticipada implica incumplir el SLA, con las penalidades contractuales que eso conlleva. Por eso, priorizar la sensibilidad a costa de algo de precisión es una decisión razonable. El semáforo propuesto convierte el pronóstico en una herramienta de alerta temprana directamente aplicable a la planeación de personal.

## Limitaciones

1. **Alcance de los datos:** se analizó una sola operación, de tamaño reducido, a partir de una base pública cuyas fechas no son reales; por ello no fue posible modelar festivos ni efectos de calendario.
2. **Capacidad operativa no observada:** la base no incluye el personal efectivamente conectado. El análisis exploratorio mostró que el volumen de llamadas explica poco del nivel de servicio por sí solo, lo que sugiere que la capacidad operativa es una variable determinante no observada.
3. **Modelos univariados:** ambos modelos se evaluaron solo con la historia del nivel de servicio.
4. **Métrica disponible:** la base mide el nivel de servicio a 20 segundos, lo que obligó a expresar la meta como 70/20.

## Trabajo futuro

- Incorporar variables externas que permitan anticipar los choques abruptos, como el volumen pronosticado, el personal programado o el ausentismo. Tanto TimesFM como ARIMA_PLUS_XREG admiten covariables.
- Replicar el estudio con datos reales de varias operaciones BPO, con fechas reales y granularidad por intervalo (por ejemplo, cada 30 minutos).
- Evaluar versiones más recientes del modelo fundacional, como TimesFM 3.0, publicada durante el desarrollo de este trabajo.
