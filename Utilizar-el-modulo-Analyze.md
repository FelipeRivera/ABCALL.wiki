# Módulo de Análisis

## Uso del Módulo `Analyze`

Para utilizar el módulo de análisis, debes seguir estos pasos:

1. **Ejecutar el Ambiente de Docker**

   Primero, asegúrate de que el ambiente de Docker esté en funcionamiento. Esto levantará el validador con la redundancia de los microservicios. El validador generará automáticamente un archivo llamado `validator.log`, que contendrá toda la información sobre los servidores y sus respuestas.

2. **Ubicación de los Archivos de Análisis**

   Dentro del módulo `Analyze`, encontrarás dos archivos importantes:

   - **`analyze_logs.py`**: Este archivo se encarga de crear un archivo CSV basado en los logs generados por el validador.
   - **`plot_logs.py`**: Este archivo se encarga de graficar el CSV creado por el archivo `analyze_logs.py`.

3. **Ejecución Manual**

   Una vez que estés satisfecho con la información recolectada por el validador y el archivo `validator.log` esté disponible, ejecuta manualmente los archivos `analyze_logs.py` y `plot_logs.py` dentro del proyecto para procesar los logs y generar gráficos.

Con estos pasos, podrás analizar y visualizar la información recolectada por el validador de manera efectiva. Si necesitas más detalles o encuentras problemas durante el proceso, revisa la documentación o los archivos de ayuda dentro del proyecto.
