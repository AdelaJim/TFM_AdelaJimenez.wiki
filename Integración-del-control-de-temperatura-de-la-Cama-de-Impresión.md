La función del control de temperatura es garantizar que la temperatura de la cama de impresión se mantenga en un rango óptimo durante la ejecucion de las trayectorias. 

Este módulo parte del TFG de Irene Rodríguez, en el cual se desarrollo el regulador de temperatura original. En esta fase del proyecto, se han realizado ligeros cambios en el termoregulador para la integración en el flujo de trabajo en ROS.

## Estructura
El sistema de contol de temperatura se basa en los siguientes componentes:
1. **Interfaz de comunicación**
TODO: AÑADIR LINKS A LOS PROGRAMAS 
* La comunicación se realiza mediante el envio y recepción de mensajes a través del puerto serial.
* Desde ROS se envia la temperatura de consigna al regulador.
* El regulador toma esa temperatura y envia mensajes con la temperatura actual. Una vez se ha alcanzado la temperatura de consigna, se envia un mensaje de temp_ok.

2. **Hardware del regulador de temperatura**
* Sensor de temperatura (termopar) conectado a la cama
* Microcontrolador (ESP8266) encargado de regular la temperatura y comunicarse con ROS2.

A continuación se muestra un esquema del hardware. 

![image](https://github.com/user-attachments/assets/f9727652-4268-4c4b-830b-eacfb7665602)