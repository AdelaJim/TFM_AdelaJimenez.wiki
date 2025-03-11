El sistema desarrollado se basa en una arquitectura modular, mediante la implementación de diferentes nodos en ROS2. De esta manera, cada nodo es el encargado de una funcionalidad específica. Esta estructura se ha diseñado para garantizar una mayor escalabilidad y flexibilidad, permitiendo la integración de nuevas funcionalidades en un futuro.
+ poner foto del diagrama de nodos 

## CartesianPathNode()
Este nodo, implementado durante el ediciones anteriores del INGENIA y en el TFM anteriores,  es el encargado de calcular la trayectoria en función de los puntos introducidos, la posición inicial y el número de puntos. 

Su estructura es: 

## MyActionClientNode()
Igual al anterior, este nodo ya estaba implementado y se encarga de la ejecución de la trayectoria una vez ha sido calculada. De esta forma se asegura que no hay ninguna colisión.

Su estructura es:

## GcodeParserNode()
Este nodo es el encargado de leer los parámetros de impresión y las posiciones desde el archivo G-code. Una vez han sido leidos, se distribuyen al nodo Master mediante topics. 
Para ver los diferentes datos extraidos, pu

Funcionalidad:

Leer la trayectoria de impresión desde el G-code.

Extraer y publicar datos como:

Posición (X, Y, Z).

Orientación (I, J, K, W).

Velocidad de impresión.

Temperatura de la cama y del extrusor.

Estado de los motores (ON/OFF).

Comunicación:

Publica en:

/gcode/positions (String): Datos de trayectoria.

/gcode/temp_cama (Float64): Temperatura de la cama.

/gcode/temp_extrusor (Float64): Temperatura del extrusor.

/gcode/motores_on (Bool): Estado de los motores.

Suscribe a:

/master/setup_done (Bool): Confirmación de que el sistema está listo.
Su estructura es: 

## TemperatureControllerNode()
Gracias a este nodo, se consigue la comunicación con la placa esp32 encargada de controlar la temperatura de la cama de impresión. Este nodo mantiene la comunicación con la placa mediante puerto serial. Se comunica con el nodo Master mediante la publicación de topics.

Su estructura es: 

## MasterNode()
Este nodo es el nodo Maestro y recibe los diferentes topics y los redirige según sea necesario. De la misma manera, se encarga de establecer el flujo de trabajo durante todo el proceso de impresión. 

Su estructura es: 


+ tabla resumen de los diferentes topic, tipo, publisher y suscriber
+ diagrama de los diferentes estados de funcionamiento. 

## SuperLoggerNode()
Este nodo externo, ya ha sido implementado en trabajos anteriores. Se encarga de supervisar y almacenar datos en el sistema en tiempo real, para el análisis y validación de la trayectoria.
Registra las posiciones articulares del robot y su estado. Para facilitar el análisis de posterior, dichos datos se exportan en formato CSV.
Este registro comienza gracias a la publicación del topic _/arranca_logger_topic_

