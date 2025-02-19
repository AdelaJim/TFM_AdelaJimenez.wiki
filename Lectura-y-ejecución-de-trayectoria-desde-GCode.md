Esta funcionalidad se ha desarrollado para interpretar un archivo G-code. Su principal función es extraer los puntos deseados y obtener los parámetros para la configuración de los diferentes periféricos. Para ello, se han desarollado varios archivos que se explican a continuación.
 
##  move_l_gcode.py
[move_l_gcode.py](https://github.com/AdelaJim/TFM_AdelaJimenez/blob/main/workspace/ros_ur_driver/src/trayectories/trayectories/move_l_gcode.py)

Este script es un node de ROS2 que ejecuta trayectorias basadas en el G-code. Su función principal es leer las trayeectorias definidas previamente, convertir estas posiciones y orientaciones a un formato adecuado para al generación y ejecuación de la trayectoria. Mediante el facotr de escala se pueden realiar ajsute de velocidad.  Para registrar los datos durante la ejecución, tiene un logger integrado.

### Funcionamiento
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
[parseo_gcode.py](https://github.com/AdelaJim/TFM_AdelaJimenez/blob/main/workspace/ros_ur_driver/src/trayectories/trayectories/parseo_gcode.py)

Este script es el encargado de interpretar archivos G-code y extraer la información relevante para la ejecución de trayectorias en un robot UR10. Su propósito principal es leer los comandos G-code y extraer datos, que serán utilizados en move_l_gcode.py como:
* Posiciones y orientaciones (X, Y, Z, I, J, K, W).
* Velocidad de impresión (F).
* Temperatura del extrusor (M109).
* Temperatura de la cama (M190).
* Estado de los motores (M17, M18, M84).

### Funcionamiento
1. Apertura y lectura del archivo G-code:
* Se lee el archivo línea por línea.
* Se ignoran comentarios y líneas vacías.
2. Extracción de información relevante:
* Se identifican comandos clave (G1, M109, M190, etc.).
* Se extraen los valores de posición (X, Y, Z), orientación (I, J, K, W), velocidad de impresión (F) y configuración de periféricos.
3. Conversión de datos:
* Se convierten los valores extraídos en float.
* Se almacenan en listas para su posterior uso en move_l_gcode.py.
4. Devolución de los datos procesados:
* Se devuelve la lista de posiciones, velocidades y configuraciones de periféricos.

### Ejemplo de uso 

![{FE50A967-D0A5-412A-8DAC-F84F030E126A}](https://github.com/user-attachments/assets/4756ea9c-9b03-42ff-92d7-f95d8a541edc)

## G-code
[generated_gcode.gcode](https://github.com/AdelaJim/TFM_AdelaJimenez/blob/main/workspace/ros_ur_driver/src/trayectories/data/generated_gcode.gcode)

Para que parseo_gcode.py funcione correctamente, el archivo G-code debe seguir un formato estructurado. Se permiten líneas de comentarios, indicadas con ; que serán ignoradas durante el procesamiento:

![{E077C2FC-9034-4FC8-905D-606AE07EC11A}](https://github.com/user-attachments/assets/cbaa1e46-6922-4ca2-bdc2-5df8f429c224)
