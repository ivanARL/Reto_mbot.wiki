## Introducción:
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

## Metodología:

El desarrollo del sistema autónomo seguidor de línea basado en visión por computadora implicó la implementación de procesamiento de imagen y cálculo de decisiones angulares, asi como comunicación serial mediante el protocolo UART entre una Raspberry Pi y el mBot Mega, a continuación se describe detalladamente cada etapa del proceso seguido:

**Configuración del sistema de captura y percepción (Raspberry Pi)**

Se inició con la configuración de la Raspberry Pi como unidad central de procesamiento, la cual se encargó de capturar el entorno mediante una cámara USB conectada directamente al dispositivo. Esta cámara fue utilizada para obtener imágenes en tiempo real del área de operación del robot, el lenguaje de programación utilizado fue Python, aprovechando las capacidades de la biblioteca OpenCV para el procesamiento de imágenes, la imagen obtenida fue convertida al espacio de color HSV, ya que este modelo permite una mejor discriminación de colores bajo diferentes condiciones de iluminación. Posteriormente, se aplicó una máscara de color amarillo con el fin de aislar únicamente la línea guía que debía ser seguida por el robot.

**Procesamiento de imagen y detección de trayectoria**

Una vez obtenida la imagen filtrada con la línea amarilla destacada, se convirtió a escala de grises y se aplicó un desenfoque gaussiano para eliminar ruido y facilitar la detección de bordes, luego, se utilizó el algoritmo de detección de bordes de Canny para resaltar los contornos relevantes, para enfocar el análisis únicamente en la parte útil del entorno, se definió una región de interés (ROI) sobre la imagen, esta ROI permitió descartar información irrelevante de otras zonas, enfocando el análisis exclusivamente en el frente del robot, a continuación, se aplicó la Transformada de Hough probabilística, una técnica matemática que permite detectar líneas rectas en imágenes con bordes. Esta transformada devolvió un conjunto de segmentos de línea detectados dentro de la ROI, cada línea fue analizada para calcular su ángulo de inclinación con respecto al eje horizontal.

**Cálculo del ángulo de conducción**

Con los ángulos individuales de cada línea detectada, se aplicó un algoritmo de filtrado que eliminó valores atípicos y se realizó una corrección de ángulos negativos para asegurar coherencia en la interpretación de la dirección, posteriormente, se calculó el promedio de los ángulos válidos, lo cual proporcionó una estimación de la dirección general de la trayectoria. Este valor fue interpretado bajo la siguiente lógica:

* Un ángulo promedio de 90° indica una trayectoria recta.

* Valores menores a 90° indican una desviación hacia la derecha.

* Valores mayores a 90° corresponden a una curva hacia la izquierda.

El ángulo de conducción así determinado fue formateado como una cadena de texto y preparado para su transmisión al sistema de control del mBot Mega.

**Comunicación serial UART con el mBot Mega**

La Raspberry Pi estableció comunicación con el mBot Mega a través del protocolo UART, utilizando el puerto /dev/ttyUSB0. Se configuró una tasa de transmisión de 9600 baudios, con una palabra de datos de 8 bits, sin paridad, y un bit de parada. La transmisión se realizó utilizando la biblioteca serial de Python, el ángulo calculado fue enviado por UART en formato de texto, seguido de un salto de línea como carácter de finalización para que el receptor pudiera delimitar correctamente cada mensaje, se consideró también la seguridad eléctrica de la conexión, ya que la Raspberry Pi opera a 3.3V lógicos y el mBot Mega (basado en Arduino) a 5V. Por ello, se recomienda el uso de un adaptador de nivel lógico o divisor de voltaje para evitar daños al puerto de la Raspberry Pi.

**Recepción y control de movimiento (mBot Mega)**

En el mBot Mega, que funciona con un sistema de control basado en FreeRTOS, se programó una tarea dedicada a la recepción de datos vía UART. Esta tarea escucha el puerto serial, interpreta los datos recibidos como un valor numérico correspondiente al ángulo de conducción, y en función de este valor, emite instrucciones de movimiento hacia los motores del vehículo robótico, el sistema fue diseñado para que, en función del ángulo recibido, el robot ajuste la velocidad relativa de sus ruedas y logre tomar curvas suaves o mantener una trayectoria recta según corresponda, esta lógica de control permite un comportamiento reactivo en tiempo real, haciendo que el robot siga de forma autónoma la línea amarilla del entorno.

**Alimentación y operación autónoma**

Para lograr autonomía de operación, la Raspberry Pi fue alimentada mediante una powerbank, lo que eliminó la necesidad de una fuente de energía fija y permitió la movilidad del sistema, además, se utilizó la herramienta VNC Viewer para el acceso remoto al entorno gráfico de la Raspberry Pi, lo cual facilitó la programación, depuración y supervisión del sistema desde una computadora externa sin necesidad de un monitor físico.

**Entradas:**

* Imagen capturada en tiempo real desde la cámara USB.

* Señal de línea amarilla procesada por OpenCV.

* Cálculo de ángulo de trayectoria.

**Salidas**

* Ángulo de conducción enviado por UART desde la Raspberry Pi.

* Movimiento físico del mBot Mega de acuerdo al ángulo recibido.

**Condiciones de operación:**

* Velocidad de transmisión UART: 9600 baudios.

* Bits de parada: 1.

* Tamaño de palabra: 8 bits.

* Puerto de comunicación: /dev/ttyUSB0 (en Raspberry Pi).

* Formato del mensaje: cadena de texto terminada en salto de línea (\n).

* Nivel de voltaje: 3.3V en Raspberry Pi / 5V en Arduino; requiere adaptación lógica.

* Frecuencia de actualización: Envío de ángulo cada 0.1 segundos (10 Hz aprox.).

* Frecuencia de captura de imagen: limitada por el procesamiento y resolución de la cámara.

## Análisis del código (Mbot_mega.ino):


## Análisis del código (Rasberry.py):

```python
import cv2
import numpy as np
import time
import serial
```

serial permite establecer comunicación UART (serial) entre la Raspberry Pi y otro dispositivo (como el Arduino), ademas, time se usa para generar pausas temporales entre acciones, como mostrar mensajes.

***


## Análisis del código (Rasberry.py):



## Resultados:

**Resultado esperado:**

Se esperaba que el sistema fuese capaz de seguir de forma autónoma una línea amarilla trazada en el entorno, utilizando procesamiento de imagen desde una cámara USB y análisis computacional en tiempo real en una Raspberry Pi, mediante el uso de OpenCV, se debía detectar la línea guía, identificar su orientación mediante algoritmos como Canny y la Transformada de Hough, y calcular un ángulo de conducción promedio, este ángulo debía enviarse a través de comunicación UART al mBot Mega, que, al recibirlo, ajustaría su trayectoria en función del valor recibido y se anticipaba un comportamiento suave y estable, con capacidad de tomar curvas y mantenerse sobre la línea sin desviarse, todo ello en operación completamente autónoma gracias al uso de una powerbank, también se esperaba que la estructura física del robot, con todos los dispositivos montados (Raspberry Pi, cámara, alimentación y cableado), fuese robusta, compacta y funcional.

**Resultado obtenido:**

El sistema funcionó de manera satisfactoria, cumpliendo con los objetivos esperados tanto en software como en hardware. La Raspberry Pi, equipada con una cámara USB, logró capturar imágenes en tiempo real y aplicar correctamente los filtros y transformaciones necesarias para detectar la línea amarilla, el procesamiento de imágenes mediante OpenCV permitió calcular con precisión el ángulo de orientación de la trayectoria, con una frecuencia de actualización cercana a los 10 Hz, suficiente para una respuesta fluida del robot, los ángulos calculados se enviaron correctamente al mBot Mega a través del protocolo UART, con un formato de cadena de texto terminada en salto de línea y en el mBot, un sistema basado en FreeRTOS se encargó de recibir los datos, interpretarlos y ejecutar los movimientos apropiados mediante el control diferencial de motores. La lógica de control permitió mantener la trayectoria sobre la línea, ajustando en tiempo real la dirección del vehículo.

Desde el punto de vista físico, el montaje del sistema fue exitoso, todos los componentes quedaron firmemente integrados sobre la estructura del mBot Mega. La Raspberry Pi fue colocada en la parte superior, con acceso a sus puertos y su cámara orientada al frente del robot, la alimentación mediante una powerbank permitió operar sin conexión a corriente fija, y se utilizó VNC Viewer para el control remoto durante pruebas y ajustes, durante las pruebas, el vehículo fue capaz de seguir la línea amarilla con éxito, realizar giros suaves en curvas y mantener una trayectoria recta cuando correspondía. No se observaron pérdidas de comunicación ni errores en la transmisión de datos, el comportamiento del sistema fue robusto y consistente bajo condiciones normales de iluminación.

**Integración de hardware: Raspberry Pi, cámara USB y powerbank sobre plataforma mBot Mega**

![image](https://github.com/user-attachments/assets/dc18628a-a2b3-4f28-8ba3-6e0844c9fef4)
![image](https://github.com/user-attachments/assets/e82a7ddc-94ca-41a1-9773-895d845278a5)
![image](https://github.com/user-attachments/assets/0544edbe-5393-4918-bb85-12829c475b81)
![image](https://github.com/user-attachments/assets/c52b10a7-083e-496a-90c3-176c7afe8c6d)

**Errores detectados y calibración:**

Durante la implementación, se identificó inicialmente un fallo de comunicación entre la Raspberry Pi y el mBot Mega (MegaPi x1) mediante UART, ya que aunque la Raspberry transmitía correctamente los datos, el MegaPi no los recibía, este problema se debía a la ausencia de configuración de interrupciones UART en el código del MegaPi, lo que impedía la lectura continua de datos entrantes, se resolvió implementando una interrupción por recepción (USART_RX_vect) y un buffer circular para manejar adecuadamente la entrada de caracteres, asimismo, se verificó cuidadosamente la coincidencia de los parámetros UART entre ambos dispositivos, asegurando que los bits de datos, paridad y bits de parada fueran idénticos (formato 8N1 a 9600 baudios), para evitar la recepción de caracteres corruptos o basura, se utilizó la función .decode('utf-8').strip() en la Raspberry Pi, lo que permitió limpiar correctamente los datos recibidos.

En cuanto al comportamiento de movimiento, se identificó que los giros del robot eran demasiado lentos o débiles para responder a tiempo en curvas cerradas, especialmente debido al nuevo ángulo de la cámara, que detecta las curvas con anticipación, para resolverlo, se implementó una estrategia de retardo (delay de 1.5 segundos) que permite que el robot gire cuando ya está en la curva, además de aumentar la velocidad de giro en ángulos pronunciados y también se ajustó la lógica de corrección para mantener la trayectoria centrada entre dos líneas, y se calibraron los giros pequeños con más potencia para mejorar la precisión en la dirección.

## Conclusión:

El desarrollo de un sistema autónomo de seguidor de línea basado en visión por computadora utilizando una Raspberry Pi y un mBot Mega demostró la viabilidad y efectividad de combinar procesamiento de imagen en tiempo real con control embebido por UART, la implementación logró que el robot interpretara adecuadamente su entorno a través de la cámara, identificando líneas de guía y convirtiéndolas en decisiones de movimiento precisas, gracias a una lógica angular basada en el cálculo de ángulos a partir de transformadas de Hough y detección de bordes, el protocolo UART demostró ser una solución eficaz y sencilla para la transmisión de datos entre microcontroladores y sistemas embebidos, como MegaPi x1 y Raspberry Pi y para garantizar un funcionamiento correcto, fue fundamental asegurar la compatibilidad de los niveles de voltaje entre los dispositivos, así como configurar correctamente los parámetros de comunicación (baudrate, bits de datos, paridad y bits de parada), además de implementar rutinas de recepción confiables en el mBot Mega, incluyendo interrupciones y buffers de lectura.

El sistema fue capaz de operar de forma completamente autónoma, alimentado por una powerbank, y controlado remotamente a través de VNC Viewer, las pruebas demostraron una respuesta estable, con capacidad de tomar curvas y mantener la línea bajo condiciones normales de iluminación, los ajustes realizados durante la calibración, como la implementación de retardos para giros en curvas, el aumento de la velocidad de corrección y la mejora de los pequeños giros, fueron clave para lograr un desplazamiento más fluido y adaptado al entorno.
