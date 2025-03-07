El sistema desarrollado se basa en una arquitectura modular, mediante la implementación de diferentes nodos en ROS2. De esta manera, cada nodo es el encargado de una funcionalidad específica. Esta estructura se ha diseñado para garantizar una mayor escalabilidad y flexibilidad, permitiendo la integración de nuevas funcionalidades en un futuro.
+ poner foto del diagrama de nodos 
+ tabla resumen de los diferentes topic, tipo, publisher y suscriber
## CartesianPathNode()
## MyActionClientNode()
## GcodeParserNode()
## TemperatureControllerNoder()
## MasterNode()
+ diagrama de los diferentes estados de funcionamiento. 
## SuperLoggerNode()
Este nodo externo, ya ha sido implementado en trabajos anteriores. Se encarga de supervisar y almacenar datos en el sistema en tiempo real, para el análisis y validación de la trayectoria.
Registra las posiciones articulares del robot y su estado. Para facilitar el análisis de posterior, dichos datos se exportan en formato CSV.
Este registro comienza gracias a la publicación del topic _/arranca_logger_topic_

