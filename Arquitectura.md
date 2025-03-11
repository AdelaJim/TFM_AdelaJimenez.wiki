El sistema desarrollado se basa en una arquitectura modular, mediante la implementación de diferentes nodos en ROS2. De esta manera, cada nodo es el encargado de una funcionalidad específica. Esta estructura se ha diseñado para garantizar una mayor escalabilidad y flexibilidad, permitiendo la integración de nuevas funcionalidades en un futuro.
+ poner foto del diagrama de nodos 
+ poner enlace al .py, cuando haga push

## _CartesianPathNode_
Este nodo, implementado durante el ediciones anteriores del INGENIA y en el TFM anteriores,  es el encargado de calcular la trayectoria en función de los puntos introducidos, la posición inicial y el número de puntos, antes de ser ejecutadas.

Su funcionamiento consiste en:
- Generar la trayectoria cartesiana considerando restricciones y colisiones.
- Calcular velocidades y tiempos de ejecución optimizados.
- Guardar la trayectoria generada para futuras validaciones.

La comunicación se realiza mediante:
- Servicio ROS 2 (_GetCartesianPath_): Recibe waypoints desde _MasterNode_ y devuelve la trayectoria planificada.


## _MyActionClientNode_
Igual al anterior, este nodo ya estaba implementado y se encarga de la ejecución de la trayectoria una vez ha sido calculada, enviando los comandos al UR. 

Su funcionamiento consiste en:
- Recibir la trayectoria planificada por _CartesianPathNode_
- Ejecutar la trayectoria con MoveIt!.
- Supervisar la ejecución y detectar errores.

La comunicación se realiza mediante: 
 - Acción ROS 2 (_ExecuteTrajectory_): Recibe la trayectoria desde _MasterNode_ y la ejecuta en el robot.

## _GcodeParserNode_
Este nodo es el encargado de leer los parámetros de impresión y las posiciones desde el archivo G-code. Una vez han sido leidos, se distribuyen al _MasterNode_ mediante topics. 

[Ver más detalles sobre esta funcionalidad](https://github.com/AdelaJim/TFM_AdelaJimenez/wiki/Lectura-y-ejecuci%C3%B3n-de-trayectoria-desde-GCode)

La comunicación se realiza mediante los siguientes topics:
- _/gcode/positions_ : Datos de trayectoria.
- _/gcode/temp_cama_ : Temperatura de la cama.
- _/gcode/temp_extrusor_ : Temperatura del extrusor.
- _/gcode/motores_on_ : Estado de los motores.
- _/gcode/vel_impresion_ : Velocidad de impresión

## _TemperatureControllerNode_
Gracias a este nodo, se consigue la comunicación con la placa esp32 encargada de controlar la temperatura de la cama de impresión. Este nodo mantiene la comunicación con la placa mediante puerto serial. Se comunica con el nodo Master mediante la publicación de topics.

[Ver más detalles sobre el controlador](https://github.com/AdelaJim/TFM_AdelaJimenez/wiki/Integraci%C3%B3n-del-control-de-temperatura-de-la-Cama-de-Impresi%C3%B3n)

Su funcionamiento consiste en: 
- Recibir la temperatura objetivo desde _GcodeParserNode_.
- Enviar el valor de temperatura por puerto serie a Arduino.
- Esperar la confirmación de TEMP_OK 
- Monitorear continuamente la temperatura de la cama.

La comunicación se realiza mediante los siguientes topics:
- _/trayectory/temp_ok_ : Indica que la temperatura ha sido alcanzada.
- _/trayectoy/temp_cama : Indica la temperatura de consigna para el regulador
- _/monitor/temp_cama : Permite el monitoreo de la temperatura actual

Mensajes Seriales:
- Entrada: Temperatura de consigna (temp_cons).
- Salida: Valores de temperatura actual y  TEMP_OK cuando la temperatura es estable e igual a la de consigna.

## _MasterNode_
Este nodo es el nodo Maestro y recibe los diferentes topics y los redirige según sea necesario. De la misma manera, se encarga de establecer el flujo de trabajo durante todo el proceso de impresión. 




+ tabla resumen de los diferentes topic, tipo, publisher y suscriber
+ diagrama de los diferentes estados de funcionamiento. 

## _SuperLoggerNode_
Este nodo externo, ya ha sido implementado en trabajos anteriores. Se encarga de supervisar y almacenar datos en el sistema en tiempo real, para el análisis y validación de la trayectoria.
Registra las posiciones articulares del robot y su estado. Para facilitar el análisis de posterior, dichos datos se exportan en formato CSV.
Este registro comienza gracias a la publicación del topic _/arranca_logger_topic_

[Más información sobre este nodo](https://github.com/Miguel-LA/TFM_MiguelLerinAlonso/blob/main/workspace/ros_ur_driver/src/rutine_launcher/rutine_launcher/super_logger_launcher.py)
