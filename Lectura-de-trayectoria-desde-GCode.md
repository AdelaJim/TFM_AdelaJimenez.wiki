Esta funcionalidad se ha desarrollado para interpretar un archivo G-code. Su principal función es extraer los puntos deseados y obtener los parámetros para la configuración de los diferentes periféricos. Para ello, se han desarollado varios archivos que se explican a continuación.

## move_l_gcode.py
Este script es un node de ROS2 que ejecuta trayectorias basadas en el G-code. Su función principal es leer las trayeectorias definidas previamente, convertir estas posiciones y orientaciones a un formato adecuado para al generación y ejecuación de la trayectoria. Mediante el facotr de escala se pueden realiar ajsute de velocidad.  Para registrar los datos durante la ejecución, tiene un logger integrado.

### Flujo de ejecución
1.  **Lectura del G-code:**
   * Se especifica el archivo de trayectoria G-code a ejecutar.
   * Se llama a parseo_gcode.py para extraer posiciones, orientaciones, velocidades, estados de los motores y temperaturas.

2. **Cálculo de Trayectoria:**

* Se convierten los datos extraídos en una lista de poses para MoveIt!.
* Se usa compute_cartesian_path() para calcular la trayectoria.

3. **Ejecución de la Trayectoria:**
 * Se envía la trayectoria calculada a MoveIt! mediante execute_trajectory().
 * Se ajustan velocidades y tiempos según el factor de escala.

4.   **Registro de Datos:**
 * Se guarda la trayectoria calculada en un archivo CSV dentro de data/saved_trajectories/.
 * Se publica un mensaje en /arranca_logger_topic para iniciar el registro de datos.

## parseo_gcode.py


## G-code


