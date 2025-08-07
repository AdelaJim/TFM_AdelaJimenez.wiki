La función del control del extrusor es garantizar que el sistema de extrusión esté listo para depositar material a la temperatura adecuada y con los motores activos antes de iniciar la ejecución de trayectorias.

Este módulo ha sido desarrollado para integrarse con el entorno de ROS 2, a partir del diseño general de control en la célula de fabricación aditiva. A diferencia de la cama de impresión, en este caso se ha creado un nodo específico para gestionar tanto la temperatura del extrusor como el estado de sus motores.

## Estructura

El sistema de control del extrusor se basa en los siguientes componentes:

1. **Interfaz de comunicación**
La comunicación se realiza mediante el envío y recepción de mensajes a través del puerto serie:
- Desde ROS 2 se envían ([move_l_nodes.py](https://github.com/AdelaJim/TFM_AdelaJimenez/blob/main/workspace/ros_ur_driver/src/trayectories/trayectories/move_l_nodes.py)): 
  * La temperatura de consigna del extrusor (extraída del G-code).
  * El estado de los motores (ON/OFF), también indicado en el G-code.
- El microcontrolador envía:
  * La temperatura actual durante el calentamiento. 
  * La señal "TEMP_OK" cuando se ha alcanzado la temperatura solicitada.


Este proceso está gestionado por el nodo ExtruderControllerNode.

2. **Hardware del controlador del extrusor**
- Sensor de temperatura acoplado al hotend del extrusor.
- Placa de control ESP8266 encargada de regular el cartucho calefactor del extrusor y activar o desactivar los motores de extrusión.

 Ver [Controlador del extrusor](https://github.com/AdelaJim/TFM_AdelaJimenez/tree/main/control_unit/controlador_extrusor)


Para conexionar los diferentes elementos involucrados se ha realizado este montaje:
![conexion_extrusor](https://github.com/user-attachments/assets/0bfef5a4-3f4e-4ad0-9e7b-bc3ac1e03884)


