# 1. Introducción
Bienvenid@ a la documentación del proyecto de "Integración de la arquitectura en ROS2 de una célula robotizada para fabricación aditiva". Este trabajo integra distintos módulos de hardware y software en un entorno coordinado y escalable, con el robot UR10 como núcleo de operación. En esta wiki se documentan los principales nodos, flujos de trabajo, controladores y estrategias utilizadas durante el desarrollo.

# 2. Contexto y Objetivos
Este proyecto es una continuación del trabajo realizado por Miguel Lerín Alonso en su TFM "Diseño, Implementación y Validación de Arquitectura en ROS2 para Estación Robotizada de Fabricación Aditiva". Asimismo, se desarrolla en colaboración con el equipo de Ingenia 2024-2025, con el objetivo de seguir avanzando en su integración y optimización.

Tiene como finalidad implementar una célula robótica basada en ROS 2 para la fabricación aditiva no planar mediante extrusión de material, integrando todos los elementos necesarios (robot, extrusor, cama calefactada, sensores y controladores) en una arquitectura modular, escalable y funcional.

Los objetivos específicos son:

- Diseñar y desarrollar una arquitectura software modular basada en ROS 2, que permita coordinar los distintos componentes del sistema. 
- Implementar una máquina de estados que orqueste el proceso completo, desde la lectura del G-code hasta la ejecución física de la trayectoria.
- Desarrollar y conectar nodos ROS 2 para la gestión térmica de la cama y del extrusor, sincronizados con el movimiento del robot.
- Integrar el proceso de planificación de trayectorias cartesianas a partir de comandos G-code, considerando los requerimientos de deposición no planar.
- Validar experimentalmente cada módulo de forma individual y conjunta, tanto en simulación como en la estación física.
- Fabricar piezas reales bajo diferentes configuraciones de impresión, evaluando la estabilidad térmica, la sincronización de nodos y la robustez del sistema.


# 3. Arquitectura
El sistema se estructura en torno a una arquitectura modular basada en nodos ROS 2, cada uno responsable de una funcionalidad concreta. Esta modularidad permite el desarrollo y validación independiente de cada componente, mejorando la mantenibilidad y escalabilidad del sistema.

Nodos principales:
* **GcodeParser:** interpreta archivos G-code y extrae información de trayectoria, velocidades y parámetros térmicos.

* **CartesianPath:** genera trayectorias cartesianas alcanzables por el robot a partir de los puntos extraídos del G-code (desarrollado en trabajos anteriores)

* **ActionClient:** envía las trayectorias al planificador y gestiona su ejecución (desarrollado en trabajos anteriores)

* **BedController:** regula la temperatura de la cama calefactada y monitoriza posibles errores.

* **ExtruderController:** controla la temperatura y el motor del extrusor, sincronizándolo con el movimiento del robot.

* **MasterMind:** nodo maestro que gestiona la máquina de estados y coordina todos los nodos según el estado del sistema.

Más detalles en la página [Arquitectura de nodos](https://github.com/AdelaJim/TFM_AdelaJimenez/wiki/Arquitectura)


# 4. Interpretación y ejecución de G-code
Módulo encargado de la lectura y transformación de instrucciones G-code en comandos ejecutables por el sistema ROS 2. Incluye conversión de datos a trayectorias compatibles con el UR10 y publicación coordinada de comandos de temperatura y extrusión.

Más detalles en la página [Lectura de trayectoria desde GCode](https://github.com/AdelaJim/TFM_AdelaJimenez/wiki/Lectura-de-trayectoria-desde-GCode)

# 5. Control de temperatura de la cama
Implementación de un sistema de control térmico para la plataforma de impresión, mediante comunicación serial con un microcontrolador. Permite configurar la temperatura en tiempo real y garantizar una base estable para la deposición.

Más detalles en la página [Control térmico cama de impresión](https://github.com/AdelaJim/TFM_AdelaJimenez/wiki/Control-t%C3%A9rmico-cama-de-impresi%C3%B3n)

# 6. Control y comunicación con el extrusor
Desarrollo de una interfaz entre ROS 2 y el extrusor BIQU H2 V2S, que permite controlar la temperatura y la activación del motor paso a paso, garantizando la sincronización con el movimiento del robot.

Más detalles en la página [Comunicación y control del extrusor](https://github.com/AdelaJim/TFM_AdelaJimenez/wiki/Comunicaci%C3%B3n-y-control-del-extrusor)

# Memoria del proyecto
Puedes consultar el documento completo del Trabajo Fin de Máster en el siguiente enlace: [Memoria TFM](https://github.com/AdelaJim/TFM_AdelaJimenez/blob/main/TFM_Adela_Jim%C3%A9nez.pdf)