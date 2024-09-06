## Conclusión Final

En conclusión, podemos afirmar que se cumple con la historia de usuario y que la táctica de arquitectura empleada es efectiva para promover la disponibilidad del sistema. Sin embargo, se observan algunas desventajas significativas:

1. **Dependencia del Algoritmo de Comparación**: La táctica depende en gran medida de la calidad del algoritmo de comparación. En este experimento, debido a la limitada experiencia en Python, el algoritmo no alcanzó el nivel óptimo de calidad, lo que resultó en una detección de fallas que no siempre fue exitosa. A pesar de esto, la táctica en sí misma es efectiva.

2. **Consumo de Recursos**: Se notó un alto consumo de recursos físicos al mantener tres copias de un microservicio en ejecución simultáneamente. Además, el proceso de espera y comparación de respuestas por parte del validador añade una carga adicional, afectando la latencia, la escalabilidad y los costos del sistema.

En resumen, aunque la táctica de arquitectura es válida y cumple con los objetivos de disponibilidad, es fundamental mejorar la calidad del algoritmo de comparación y considerar el impacto en los recursos y costos para optimizar el sistema en futuras implementaciones.
