## Introducción
Para nuestro reto, desarrollamos un sistema de seguidor de línea utilizando visión por computadora como base para el control autónomo de un vehículo robótico, el sistema está compuesto por un mBot Mega, cuyo microcontrolador se encuentra programado con FreeRTOS para manejar las tareas en paralelo de forma eficiente y la inteligencia del sistema recae en una Raspberry Pi, encargada de capturar y procesar en tiempo real las imágenes obtenidas mediante una cámara web, a partir del análisis visual del entorno, la Raspberry genera comandos de control de dirección y movimiento, los cuales son enviados al mBot Mega a través de una conexión Bluetooth por lo que el microcontrolador del auto interpreta estas señales y ejecuta las acciones correspondientes, permitiendo al vehículo seguir una trayectoria determinada de forma autónoma.

## Herramientas utilizadas:

`mBot Mega con MegaPi x1`

* Plataforma robótica que ejecuta las instrucciones de movimiento.

* Conexión física directa a la Raspberry Pi.

`Arduino Uno (integrado en el sistema)`

* Se utiliza para programar los motores y el giro, aunque no se usó código Arduino, solo como interfaz.

`Raspberry Pi`

* Procesa en tiempo real las imágenes capturadas.

* Ejecuta el código Python para visión por computadora y control de movimiento.

* Alimentada por powerbank para autonomía.

`Webcam USB`

* Captura imágenes del entorno en tiempo real.

* Conectada directamente a la Raspberry Pi.

`Powerbank`

* Fuente de energía portátil para alimentar la Raspberry Pi.

* Garantiza movilidad del sistema.

**Python **

* Lenguaje principal de programación.

* Utilizado para todo el sistema: visión, lógica de control y comandos al robot.

**OpenCV**

* Captura de video.

* Detección de bordes con Canny.

* Detección de líneas mediante Transformada de Hough.

* Cálculo del ángulo promedio y determinación de la dirección.

**Algoritmo de control angular personalizado**

* Corrección de ángulos negativos.

* Promedio de líneas detectadas.

* Cálculo del ángulo de conducción respecto a 90°:

* < 90°: giro a la derecha.

* 90°: giro a la izquierda.

**Raspberry Pi OS**

* Sistema operativo base para ejecutar Python y manejar la cámara.

**VNC Viewer**

* Acceso remoto a la Raspberry Pi mediante IP.

* Permite desarrollo y pruebas sin monitor físico.












