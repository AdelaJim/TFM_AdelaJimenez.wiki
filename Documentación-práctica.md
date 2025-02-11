# 1. Introducción
Bienvenido a la documentación del desarrollo de este proyecto, cuyo objetivo es la integración de lso distintos componentes en ROS 2 para la implementación de una célula robótica con un UR10 destinada a la fabricación aditiva no plana. En esta wiki se registrarán los distintos módulos y funcionalidades desarrolladas.

# 2. Objetivos
Este proyecto es una continuación del trabajo realizado por Miguel Lerín Alonso en su TFM "Diseño, Implementación y Validación de Arquitectura en ROS2 para Estación Robotizada de Fabricación Aditiva". Asimismo, se desarrolla en colaboración con el equipo de Ingenia 2024-2025, con el objetivo de seguir avanzando en su integración y optimización.

# 3. Estructura 
### Implementación del Módulo de Lectura y Ejecución de Trayectorias desde G-code
Este módulo se encarga de interpretar archivos G-code y transformar sus instrucciones en movimientos para el UR10. Su implementación optimiza la generación de trayectorias y facilita el control del proceso de impresión.
- Adaptar el sistema de interpretación de G-code para extraer información relevante como posición, orientación, velocidad de impresión y control de temperatura.
- Desarrollar un nodo en ROS 2 capaz de interpretar estos datos y convertirlos en trayectorias para el UR10.
- Optimizar la planificación de movimientos para mejorar la precisión y evitar colisiones.

### Integración del Sistema de Control Térmico de la Cama de Impresión en ROS 2
La cama de impresión requiere un control de temperatura preciso para garantizar la calidad de fabricación. Este módulo se encargará de sincronizar y gestionar la temperatura  dentro del entorno ROS 2.
- El desarrollo del regulador de temperatura ya está realizado, por lo que ahora se trabajará en su integración con el entorno ROS 2.
- Diseñar una comunicación eficiente entre ROS 2 y el regulador de temperatura para permitir ajustes en tiempo real durante la ejecución de la trayectoria.
- Garantizar la sincronización de los parámetros térmicos con la ejecución del G-code.