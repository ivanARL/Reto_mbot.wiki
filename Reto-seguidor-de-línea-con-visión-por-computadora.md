## Introducción
Para nuestro reto, desarrollamos un sistema de seguidor de línea utilizando visión por computadora como base para el control autónomo de un vehículo robótico, el sistema está compuesto por un mBot Mega, cuyo microcontrolador se encuentra programado con FreeRTOS para manejar las tareas en paralelo de forma eficiente y la inteligencia del sistema recae en una Raspberry Pi, encargada de capturar y procesar en tiempo real las imágenes obtenidas mediante una cámara web, a partir del análisis visual del entorno, la Raspberry genera comandos de control de dirección y movimiento, los cuales son enviados al mBot Mega a través de una conexión Bluetooth por lo que el microcontrolador del auto interpreta estas señales y ejecuta las acciones correspondientes, permitiendo al vehículo seguir una trayectoria determinada de forma autónoma.

## Herramientas utilizadas:

* Raspberry Pi

Pantalla OLED de 126x64 píxeles

Webcam USB (para capturar imágenes en la Raspberry Pi)

Memoria microSD de 16 GB clase 10 o U1












