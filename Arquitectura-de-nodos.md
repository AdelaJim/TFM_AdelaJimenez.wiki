El sistema desarrollado se basa en una arquitectura modular, mediante la implementación de diferentes nodos en ROS2. De esta manera, cada nodo es el encargado de una funcionalidad específica. Esta estructura se ha diseñado para garantizar una mayor escalabilidad y flexibilidad, permitiendo la integración de nuevas funcionalidades en un futuro.

Script donde podemos ver esta arquitectura implementada: [move_l_nodes.py](https://github.com/AdelaJim/TFM_AdelaJimenez/blob/main/workspace/ros_ur_driver/src/trayectories/trayectories/move_l_nodes.py)


![rqt_style_master_centered_no_otros](https://github.com/user-attachments/assets/d09bf724-b80d-4575-91df-691e845be346)



## _CartesianPathNode_
Este nodo se encarga del cálculo de trayectorias en espacio cartesiano antes de ser ejecutadas por el robot. Se encarga de convertir los waypoints generados a partir del G-code en una trayectoria continua y optimizada que pueda ser ejecutada de manera fluida y precisa por el robot UR10.

Su funcionamiento consiste en:
- Recibe los waypoints en coordendas cartesianas
- Ajusta la trayectoria para asegurar un movimiento fluido, asegurando la continuidad y seguridad de la trayectoria.
- Retorna la trayectoria generada en coordenadas articulares para su ejecución.

La comunicación se realiza mediante:
- Servicio ROS 2 (_GetCartesianPath_): Recibe waypoints desde _MasterNode_ y devuelve la trayectoria planificada.


## _MyActionClientNode_
Este nodo es el encargado de recibir la trayectoria calculada y enviarla al robot para su ejecución utilizando MoveIt! Se comunica con el servidor de ejecución de trayectorias y se asegura de que los movimientos sean ejecutados en el orden correcto, respetando las velocidades y restricciones definidas.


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

## _BedControllerNode_
Gracias a este nodo, se consigue la comunicación con la placa Arduino encargada de controlar la temperatura de la cama de impresión. Este nodo mantiene la comunicación con la placa mediante puerto serial. Se comunica con el nodo Master mediante la publicación de topics.

[Ver más detalles sobre el controlador](https://github.com/AdelaJim/TFM_AdelaJimenez/wiki/Integraci%C3%B3n-del-control-de-temperatura-de-la-Cama-de-Impresi%C3%B3n)

Su funcionamiento consiste en: 
- Recibir la temperatura objetivo desde _GcodeParserNode_.
- Enviar el valor de temperatura por puerto serie a Arduino.
- Esperar la confirmación de _TEMP_OK_
- Monitorear continuamente la temperatura de la cama.

La comunicación se realiza mediante los siguientes topics:
- _/check/cama_ok_: Indica que la temperatura ha sido alcanzada.
- _/trajectoy/temp_cama_ : Indica la temperatura de consigna para el regulador
- _/monitor/temp_cama_ : Permite el monitoreo de la temperatura actual

Mensajes Seriales:
- Entrada: Temperatura de consigna (_temp_cons_).
- Salida: Valores de temperatura actual y  _TEMP_OK_ cuando la temperatura es estable e igual a la de consigna.

## _ExtruderControllerNode_
Este nodo se encarga de la comunicación con el Arduino que controla deposición. Este nodo mantiene la comunicación con la placa mediante puerto serial. Se comunica con el nodo Master mediante la publicación de topics.

[Ver más detalles sobre el controlador](https://github.com/AdelaJim/TFM_AdelaJimenez/wiki/Comunicaci%C3%B3n-y-control-del-extrusor)

Su funcionamiento consiste en: 
- Recibir la temperatura objetivo desde _GcodeParserNode_.
- Enviar el valor de temperatura por puerto serie a Arduino.
- Esperar la confirmación de _TEMP_OK_
- Enviar las velocidades/ flujo de impresión al controlador.
- Monitorear continuamente la temperatura.


La comunicación se realiza mediante los siguientes topics:
- _/check/ext_ok_: Indica que la temperatura ha sido alcanzada.
- _/trajectoy/temp_cama_ : Indica la temperatura de consigna para el regulador
- _/monitor/temp_extrusor_ : Permite el monitoreo de la temperatura actual

Mensajes Seriales:
- Entrada: Temperatura de consigna (_temp_cons_) y velocidades de impresión.
- Salida: Valores de temperatura actual y  _TEMP_OK_ cuando la temperatura es estable e igual a la de consigna.


## _MasterNode_
Este nodo es el nodo Maestro y recibe los diferentes topics y los redirige según sea necesario. De la misma manera, se encarga de establecer el flujo de trabajo entre los diferentes estados e funcionamiento durante todo el proceso de impresión.

Estados de funcionamiento: 
- **INCIO**: Se verifica que se han leido correctamente los datos de temperatura desde el Gcode 
- **SETUP**: Se inicia el proceso de calentamiento de la cama y del extrusor. También se realizan unos movimientos de aproximación y calibración.
- **EJECUTAR TRAYECTORIA**: Una vez completado el proceso de setup, se calcula la trayectoria y se prosigue a la ejecución. Durante este proceso, se monitorea la temperatura de los periféricos.
- **SHUTDOWN**: Una vez se ha completado la trayectoria, se procede al apagado de los periféricos.
- **ERROR**: En caso de alguna anomalia de funcionamiento, se activa, provocando la detención.  (Este modo solo contempla algunos errores por ahora)
+ diagrama de los diferentes estados de funcionamiento. 

<img width="801" height="686" alt="{CA755B05-1D9C-45DA-A95D-BC6E1536312A}" src="https://github.com/user-attachments/assets/1f98e88b-3fc7-443a-b90c-8a88611e0d97" />

La comunicación se realiza mediante topics que interactuan con los diferentes nodos. En la siguiente imagen podemos ver un cuadro resumen de estos topics.

![{34F8B511-767A-45F3-BC27-1C2E489A59F4}](https://github.com/user-attachments/assets/9b897183-a4b7-4522-9333-eb6cbd68ed60)

## _SuperLoggerNode_
Este nodo externo, ya ha sido implementado en trabajos anteriores. Se encarga de supervisar y almacenar datos en el sistema en tiempo real, para el análisis y validación de la trayectoria.
Registra las posiciones articulares del robot y su estado. Para facilitar el análisis de posterior, dichos datos se exportan en formato CSV.
Este registro comienza gracias a la publicación del topic _/arranca_logger_topic_

[Más información sobre este nodo](https://github.com/Miguel-LA/TFM_MiguelLerinAlonso/blob/main/workspace/ros_ur_driver/src/rutine_launcher/rutine_launcher/super_logger_launcher.py)


En la siguiente imagen podemos ver los diferentes sistemas hardware involucrados y sus elementos de conexión: 
<img width="1234" height="678" alt="{174C5E10-E651-4FD8-96FB-5421A58EB83C}" src="https://github.com/user-attachments/assets/127933d3-e25c-4fdc-9e04-f5f15e46ffc6" />
