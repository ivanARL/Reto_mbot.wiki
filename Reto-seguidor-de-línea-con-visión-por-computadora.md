## Introducción
Para nuestro reto, se desarrolló un sistema autónomo de seguidor de línea utilizando visión por computadora como principal mecanismo de percepción del entorno, el sistema está conformado por un vehículo robótico mBot Mega, que ejecuta acciones de movimiento basadas en las decisiones generadas por una Raspberry Pi, la cual actúa como unidad central de procesamiento.

La Raspberry Pi captura imágenes del entorno mediante una cámara USB conectada al sistema, estas imágenes son procesadas para detectar los bordes de la trayectoria utilizando el algoritmo de Canny, y posteriormente se identifican las líneas del camino con la Transformada de Hough, a partir de las líneas encontradas, se calculan los ángulos de orientación, corrigiendo aquellos negativos, y se obtiene el promedio de ángulos para estimar la dirección general de la trayectoria. Finalmente, se determina el ángulo de conducción, donde un valor promedio de 90° representa una trayectoria recta, valores menores implican un giro a la derecha y mayores, un giro a la izquierda.

Este enfoque permite que el vehículo siga una línea de forma autónoma, tomando decisiones de conducción en tiempo real, con el apoyo de una powerbank que alimenta la Raspberry Pi, asegurando la movilidad del sistema sin depender de fuentes fijas de energía, para facilitar la programación y monitoreo remoto, se utilizó VNC Viewer, accediendo a la Raspberry mediante su dirección IP desde una computadora externa.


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

`Python `

* Lenguaje principal de programación.

* Utilizado para todo el sistema: visión, lógica de control y comandos al robot.

`OpenCV`

* Captura de video.

* Detección de bordes con Canny.

* Detección de líneas mediante Transformada de Hough.

* Cálculo del ángulo promedio y determinación de la dirección.

`Algoritmo de control angular personalizado`

* Corrección de ángulos negativos.

* Promedio de líneas detectadas.

* Cálculo del ángulo de conducción respecto a 90°:

* < 90°: giro a la derecha.

* 90°: giro a la izquierda.

`Raspberry Pi OS`

* Sistema operativo base para ejecutar Python y manejar la cámara.

`VNC Viewer`

* Acceso remoto a la Raspberry Pi mediante IP.

* Permite desarrollo y pruebas sin monitor físico.

## Herramientas utilizadas:









