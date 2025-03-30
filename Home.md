# 1. Introducción
Bienvenido a la documentación del desarrollo de este proyecto, cuyo objetivo es la integración de los distintos componentes en ROS 2 para la implementación de una célula robótica con un UR10 destinada a la fabricación aditiva no plana. En esta wiki se registrarán los distintos módulos y funcionalidades desarrolladas.

# 2. Objetivos
Este proyecto es una continuación del trabajo realizado por Miguel Lerín Alonso en su TFM "Diseño, Implementación y Validación de Arquitectura en ROS2 para Estación Robotizada de Fabricación Aditiva". Asimismo, se desarrolla en colaboración con el equipo de Ingenia 2024-2025, con el objetivo de seguir avanzando en su integración y optimización.

# 3. Estructura 
## Arquitectura
El sistema desarrollado se basa en una arquitectura modular, mediante la implementación de diferentes nodos en ROS2. De esta manera, cada nodo es el encargado de una funcionalidad específica. Esta estructura se ha diseñado para garantizar una mayor escalabilidad y flexibilidad, permitiendo la integración de nuevas funcionalidades en un futuro.
Los principales nodos son: 
- **Nodo de cálculo de la trayectoria:** Se encarga de calcular la trayectoria, en función del número de puntos, su complejidad y la pose inicial del UR.
- **Nodo de ejecución de la trayectoria:** Es el encargado de comunicar las acciones de seguimiento y ejecución de trayectorias.
- **Nodo de lectura desde G-code:** Extrae la información relevante de los archivos G-code, donde está definida la trayectoria y  los parámetros de configuración.
- **Nodo de control de temperatura de la cama:** Se encarga de regular y comunicarse con el controlador para garantizar una temperatura óptima para la impresión.
- **Nodo de control del extrusor:** Se encarga de comunicarse con el controladore de la velocidad y temperatura de impresión.
- **Nodo Maestro:** Coordina la ejecución de la trayectoria, el estado del sistema y la interacción entre los nodos. 
- **Nodo de registro:** Se trata de un nodo externo, encargado de la supervisión y el almacenamiento de datos en el sistema.

Gracias a este enfoque, la integración de componentes es mucho más eficiente y facilita la implementación de mejoras sin afectar al sistema.


## Lectura y ejecución de trayectoria desde G-code
Este módulo se encarga de interpretar archivos G-code y transformar sus instrucciones en movimientos para el UR10. Su implementación optimiza la generación de trayectorias y facilita el control del proceso de impresión.
- Adaptar el sistema de interpretación de G-code para extraer información relevante como posición, orientación, velocidad de impresión y control de temperatura.
- Desarrollar un nodo en ROS 2 capaz de interpretar estos datos y convertirlos en trayectorias para el UR10.
- Optimizar la planificación de movimientos para mejorar la precisión y evitar colisiones.


## Integración del control de temperatura de la Cama de Impresión
La cama de impresión requiere un control de temperatura preciso para garantizar la calidad de fabricación. Este módulo se encargará de sincronizar y gestionar la temperatura.
- El desarrollo del regulador de temperatura ya está realizado, por lo que ahora se trabajará en su integración con el entorno ROS 2.
- Diseñar una comunicación eficiente entre ROS 2 y el regulador de temperatura para permitir ajustes en tiempo real durante la ejecución de la trayectoria.
- Garantizar la sincronización de los parámetros térmicos con la ejecución del G-code.

## Comunicación y control del extrusor.
El extrusor requiere un control térmico y de activación de los steppers preciso para que la deposición de material sea coherente y sincronizada con la trayectoria. Este módulo se encarga de gestionar y coordinar la temperatura de extrusión y el estado de los motores.
- Desarrollar un controlador en Arduino.
- Diseñar una comunicación entre ROS2 y Arduino para controlar dicha temperatura y activar o desactivar los motores según los parámetros definidos en el G-code.
- Garantizar que el extrusor esté preparado antes y durante la ejecución.