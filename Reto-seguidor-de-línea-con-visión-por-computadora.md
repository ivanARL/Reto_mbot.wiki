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

```cpp

#include <Arduino_FreeRTOS.h>
#include <avr/io.h>
#include <avr/interrupt.h>
#include <semphr.h>
#include <MeMegaPi.h>
```
*  Arduino_FreeRTOS.h: permite usar multitarea con FreeRTOS.

*  avr/io.h y avr/interrupt.h: acceso a registros e interrupciones del microcontrolador.

*  semphr.h: permite usar semáforos entre interrupciones y tareas.

*  MeMegaPi.h: controla los motores del MBot.

***

```cpp
MeMegaPiDCMotor motor_1(1);
MeMegaPiDCMotor motor_9(9);
MeMegaPiDCMotor motor_2(2);
MeMegaPiDCMotor motor_10(10);
```
Cada uno corresponde a un motor conectado en un puerto específico del MegaPi.

***

```cpp

volatile int anguloRecibido = 90;
volatile bool interrupcionActiva = false;
SemaphoreHandle_t xPinASem;
TaskHandle_t xHandleMovimiento = NULL;

```
AnguloRecibido: almacena el ángulo que llega por UART, interrupcionActiva: se activa si el sensor detecta obstáculo y xPinASem: semáforo para avisar desde la interrupción.

***

```cpp

void uart_init() {
  uint16_t ubrr = 103; // Para 9600 baudios a 16 MHz
  UBRR0H = (ubrr >> 8);
  UBRR0L = ubrr;
  UCSR0B = (1 << RXEN0) | (1 << TXEN0);  // Habilitar RX y TX
  UCSR0C = (1 << UCSZ01) | (1 << UCSZ00); // 8 bits por dato
}
Configura el puerto serial para 9600 baudios (9600 bits/segundo).

void uart_putchar(char c) {
  while (!(UCSR0A & (1 << UDRE0))); // Espera hasta que el buffer esté vacío
  UDR0 = c;
}

```
 Envía un carácter al puerto serie y espera hasta que el transmisor esté listo.

***

```cpp

void uart_print(const char* str) {
  while (*str) uart_putchar(*str++); // Envía carácter por carácter
}

```

Envía un texto completo (cadena const char*) carácter por carácter.

***

```cpp

char uart_getchar() {
  while (!(UCSR0A & (1 << RXC0))); // Espera a que haya datos
  return UDR0;
}

```

Espera a recibir un carácter y lo devuelve.

***

```cpp
bool uart_available() {
  return (UCSR0A & (1 << RXC0)); // True si hay datos por leer
}

```

Verifica si hay un byte disponible en el buffer de recepción UART y esta función es útil para evitar bloqueos al leer UART, permitiendo leer solo si hay datos.

***
```cpp
bool uart_available() {
  return (UCSR0A & (1 << RXC0)); // True si hay datos por leer
}

```

Verifica si hay un byte disponible en el buffer de recepción UART y esta función es útil para evitar bloqueos al leer UART, permitiendo leer solo si hay datos.

***

```cpp
void motor_foward_left_run(int16_t speed)  { motor_10.run(speed);     } // Motor delantero izquierdo
void motor_foward_right_run(int16_t speed) { motor_1.run(-speed);     } // Motor delantero derecho
void motor_back_left_run(int16_t speed)    { motor_2.run(speed);      } // Motor trasero izquierdo
void motor_back_right_run(int16_t speed)   { motor_9.run(-speed);     } // Motor trasero derecho

```

Estas funciones activan los motores en la dirección y velocidad deseada, algunos motores se invierten (-speed) porque están montados en sentido opuesto.

***

```cpp
void move_control(int16_t vx, int16_t vy, int16_t vw) {
  int16_t fl = vy + vx + vw;
  int16_t fr = vy - vx - vw;
  int16_t bl = vy - vx + vw;
  int16_t br = vy + vx - vw;

  motor_foward_left_run(fl);
  motor_foward_right_run(fr);
  motor_back_left_run(bl);
  motor_back_right_run(br);
}

```

Mueve el robot usando cinemática diferencial:

* vx: movimiento lateral

* vy: hacia adelante o atrás

* vw: rotación
***

```cpp

void tareaRecibirAngulo(void *pvParameters) {
  static char input[10];
  static uint8_t index = 0;

```

Recibe caracteres uno a uno desde la UART y guarda hasta tener un número terminado con \n (fin de línea).

***

```cpp

void stop_motors() {
  move_control(0, 0, 0); // Detiene el movimiento
}

```

Detiene todos los motores enviando velocidad cero a cada uno, es una función de seguridad para frenar el robot.

***

```cpp
 while (1) {
      while (uart_available()) {
        char c = uart_getchar();
        if (c == '\n') {
          input[index] = '\0';
          int ang = atoi(input);

```

Guarda hasta tener un número terminado con \n (fin de línea).

***

```cpp
void tareaRecibirAngulo(void *pvParameters) {
  static char input[10];
  static uint8_t index = 0;
  while (1) {
    while (uart_available()) {
      char c = uart_getchar();
      if (c == '\n') {
        input[index] = '\0';
        int ang = atoi(input);
        if (ang < 0) ang = -ang;
        if (ang >= 0 && ang <= 180) {
          anguloRecibido = ang;
          uart_print("Angulo recibido: ");
        } else {
          uart_print("Valor no valido: ");
        }
        uart_print(input);
        uart_putchar('\n');
        index = 0;
      } else if (c != '\r' && index < sizeof(input) - 1) {
        input[index++] = c;
      }
    }
    vTaskDelay(10 / portTICK_PERIOD_MS);
  }
}


```
Esta tarea corre indefinidamente y se encarga de recibir caracteres por UART, acumula los caracteres en el arreglo input hasta encontrar un salto de línea (\n), que indica el fin del mensaje. Convierte el string en número (atoi), lo valida (0 a 180°) y lo guarda en anguloRecibido. Luego imprime el ángulo recibido por UART para verificación.


***

```cpp
void tareaControlMovimiento(void *pvParameters) {
  const int vel_recto_lento = 80;
  const int vel_curva = 120;
  const int vel_giro_fuerte = 300;
  const int vel_giro_moderado = 200;

  int contadorCurva = 0;
  bool girando = false;


```

Aquí comienza la tarea que interpreta el ángulo y decide cómo mover el robot, define diferentes velocidades para avanzar recto (vel_recto_lento), para curvas suaves (vel_curva) y para giros rápidos o moderados.

***

```cpp
  while (1) {
    if (xSemaphoreTake(xPinASem, 0) == pdPASS || interrupcionActiva) {
      stop_motors();
      while ((PINK & (1 << PK0)) == 0) {
        vTaskDelay(20 / portTICK_PERIOD_MS);
      }
      interrupcionActiva = false;
      continue;
    }


```

Primero, verifica si se ha activado el sensor (vía semáforo o bandera), si sí, detiene los motores y espera hasta que el obstáculo desaparezca (el pin A8 vuelve a estar en HIGH).

***


```cpp
    int ang = anguloRecibido;
    static bool giroDerecha = true;

```

Carga el ángulo recibido en una variable local y prepara una bandera para alternar el sentido del giro en caso de datos inválidos.

***

```cpp
    if (ang < 0 || ang > 180) {
      int giro = giroDerecha ? vel_giro_moderado : -vel_giro_moderado;
      move_control(0, -vel_curva, giro);
      giroDerecha = !giroDerecha;
      vTaskDelay(60 / portTICK_PERIOD_MS);
      girando = false;
      contadorCurva = 0;
    }


```

Si el ángulo no es válido, el robot hace un giro alternado para corregir su trayectoria hasta recibir datos válidos.

***

```cpp
    else if (ang >= 80 && ang <= 100) {
      move_control(0, -vel_recto_lento, 0);
      girando = false;
      contadorCurva = 0;
    }


```

Si el ángulo está en el rango recto (80–100°), el robot avanza hacia adelante sin girar.
***


```cpp
    else if ((ang < 80 || ang > 100) && contadorCurva < 30 && !girando) {
      move_control(0, -vel_recto_lento, 0);
      contadorCurva++;
    }


```

Si hay una desviación leve (fuera de 80–100°), espera a ver si persiste, avanzando sin girar hasta que el contador supere 30 ciclos.
***

```cpp
    else if (contadorCurva >= 30 || girando) {
      girando = true;
      if (ang < 80) {
        int giro = (ang < 50) ? vel_giro_fuerte : vel_giro_moderado;
        move_control(0, -vel_curva, giro);
      } else if (ang > 100) {
        int giro = (ang > 130) ? -vel_giro_fuerte : -vel_giro_moderado;
        move_control(0, -vel_curva, giro);
      }
      vTaskDelay(61 / portTICK_PERIOD_MS);
      girando = false;
      contadorCurva = 0;
    }



```

Si la desviación persiste (más de 30 ciclos) o ya está girando, entonces aplica un giro dependiendo de qué tan lejos esté del ángulo recto, giros más fuertes para ángulos extremos y moderados para ángulos cercanos a 90°.
***

```cpp
    vTaskDelay(46 / portTICK_PERIOD_MS);
  }
}


```

Espera un pequeño tiempo entre cada iteración de la tarea para evitar consumir demasiados recursos de la CPU.
***

```cpp
void setup() {
  uart_init();
  uart_print("Esperando datos...\n");

  DDRK &= ~(1 << PK0);
  PORTK |= (1 << PK0);

  PCICR |= (1 << PCIE2);
  PCMSK2 |= (1 << PCINT16);
  sei();

  xPinASem = xSemaphoreCreateBinary();

  xTaskCreate(tareaRecibirAngulo, "LeerSerial", 128, NULL, 1, NULL);
  xTaskCreate(tareaControlMovimiento, "Control", 128, NULL, 1, NULL);

  vTaskStartScheduler();
}



```

En el setup, se inicializa la UART, se configura el pin A8 como entrada con resistencia pull-up, se habilita la interrupción correspondiente al pin A8 (PCINT16), se crea el semáforo binario y se lanzan las dos tareas principales. Finalmente, se inicia el planificador de FreeRTOS.
***

```cpp
void loop() {
  // No se usa con FreeRTOS
}

```

La función loop() no se utiliza ya que FreeRTOS toma el control total del flujo del programa.

***

```cpp
ISR(PCINT2_vect) {
  BaseType_t xHigherPriorityTaskWoken = pdFALSE;
  if ((PINK & (1 << PK0)) == 0) {
    interrupcionActiva = true;
    xSemaphoreGiveFromISR(xPinASem, &xHigherPriorityTaskWoken);
    if (xHigherPriorityTaskWoken) taskYIELD();
  }
}


```

Esta rutina se ejecuta automáticamente cuando hay un cambio en el pin A8 (PCINT16), si el sensor indica LOW (obstáculo), activa la bandera y libera el semáforo para que la tarea principal pueda reaccionar deteniendo el robot.
***
## Análisis del código (Rasberry.py):

```python
import cv2
import numpy as np
import time
import serial
```

* cv2 corresponde a la biblioteca OpenCV, ampliamente utilizada en visión por computadora. En este código se emplea para capturar video en tiempo real desde la cámara, convertir imágenes al espacio de color HSV, aplicar máscaras de color para detectar el amarillo, detectar bordes con el filtro de Canny, encontrar líneas mediante la Transformada de Hough probabilística y superponer texto e información visual útil sobre la imagen procesada

* numpy (importado como np) es una librería para operaciones matemáticas y manejo eficiente de matrices. En este programa se utiliza para definir rangos de colores como arreglos, calcular promedios de ángulos, convertir radianes a grados y trabajar con puntos y regiones de interés geométrico dentro de las imágenes.

* time se usa para controlar intervalos de tiempo. En este código permite pausar brevemente después de abrir el puerto serial (dando tiempo al Arduino para reiniciar), y también sirve para limitar la frecuencia con la que se procesan imágenes y se envían ángulos, evitando saturar la comunicación.

* serial permite establecer comunicación UART (serial) entre la Raspberry Pi y otro dispositivo (como el mBot Mega). Se utiliza para abrir el puerto de comunicación, enviar el ángulo procesado como valor numérico al robot y manejar posibles errores si no se detecta una conexión serial activa.

***

```python
try:
    arduino = serial.Serial('/dev/ttyUSB0', 9600, timeout=1)
    time.sleep(2)
    print("Conexión con Arduino establecida.")
except serial.SerialException:
    arduino = None
    print("No se pudo abrir el puerto serial con Arduino.")
```
Aquí se intenta establecer una conexión con el Arduino a través del puerto /dev/ttyUSB0 con una velocidad de 9600 baudios. El timeout=1 indica que esperará un segundo al leer datos antes de marcar error, después de abrir el puerto, se hace una pausa de 2 segundos para que Arduino termine de reiniciarse (comportamiento típico al conectarse por serial). Si no se puede abrir el puerto, se captura la excepción, se notifica al usuario y se pone arduino = None para evitar errores posteriores.


***


```python

cap = cv2.VideoCapture(0)
```
Se inicializa la cámara web predeterminada, identificada con el índice 0, esta cámara será la fuente de video en tiempo real que se usará para detectar la línea amarilla.

***

```python

rho = 2
theta = np.pi / 180
threshold = 40
min_line_len = 50
max_line_gap = 10

```
Aquí se definen los parámetros para el algoritmo de detección de líneas de Hough. rho es la resolución de distancia en píxeles, theta es el ángulo en radianes, threshold indica el número mínimo de intersecciones necesarias para detectar una línea, min_line_len es la longitud mínima de una línea, y max_line_gap permite definir qué tan separados pueden estar los puntos que pertenecen a la misma línea.

***

```python

ultimo_tiempo = time.time()
intervalo_segundos = 0.1
imagen_con_lineas = None

```
Se inicia un contador de tiempo para controlar cada cuánto se procesa un nuevo frame con la lógica de líneas (cada 0.1 segundos). imagen_con_lineas guardará el último frame procesado con líneas detectadas.

***

```python

while True:
    ret, frame = cap.read()
    if not ret:
        print("No se pudo leer el frame de la cámara.")
        break

```
Este bucle principal del programa lee continuamente frames de la cámara, si no se puede capturar un frame (por ejemplo, si la cámara fue desconectada), se muestra un mensaje de error y se sale del bucle.

***

```python

hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)
    lower_yellow = np.array([20, 100, 100])
    upper_yellow = np.array([35, 255, 255])
    mask_yellow = cv2.inRange(hsv, lower_yellow, upper_yellow)

```
La imagen capturada se convierte del espacio de color BGR (azul, verde, rojo) a HSV (tono, saturación, valor), lo que facilita la detección de colores. Se definen los rangos para el color amarillo, y con inRange se crea una máscara binaria donde los píxeles dentro del rango son blancos (255) y los demás negros (0), esta máscara resalta las zonas amarillas del frame.

***

```python

result = cv2.bitwise_and(frame, frame, mask=mask_yellow)


```
Se aplica la máscara binaria al frame original para conservar solo las partes amarillas, esto ayuda a enfocar el procesamiento visual únicamente en los objetos amarillos de la imagen.

***

```python

 gray = cv2.cvtColor(result, cv2.COLOR_BGR2GRAY)
 blur = cv2.GaussianBlur(gray, (3, 3), 0)
 edges = cv2.Canny(blur, 50, 150)


```
El resultado se convierte a escala de grises para simplificar el análisis, luego se aplica un desenfoque gaussiano que reduce el ruido en la imagen, después, se utiliza el algoritmo de Canny para detectar bordes en la imagen, resaltando las formas que podrían ser líneas.
***


```python

vertices = np.array([[[(10, 410), (10, 100), (630, 100), (630, 410)]]], dtype=np.int32)
roi_mask = np.zeros_like(edges)
cv2.fillPoly(roi_mask, vertices, 255)
img_masked = cv2.bitwise_and(edges, roi_mask)


```
Se define una región poligonal en la imagen donde se buscarán líneas, eliminando las zonas irrelevantes, con fillPoly se pinta esta región sobre una imagen negra del mismo tamaño que los bordes detectados. Luego, se aplica la máscara para conservar sólo los bordes dentro de esa región.

***

```python

tiempo_actual = time.time()
    if tiempo_actual - ultimo_tiempo >= intervalo_segundos:
        ultimo_tiempo = tiempo_actual
        img_mask_color = cv2.cvtColor(img_masked, cv2.COLOR_GRAY2BGR)
        lines = cv2.HoughLinesP(img_masked, rho, theta, threshold, np.array([]),
                                minLineLength=min_line_len, maxLineGap=max_line_gap)
        angulos = []


```
Cada 0.1 segundos se ejecuta la lógica de detección de líneas, se convierte la imagen binaria en una imagen a color para poder dibujar encima. Después se usa la transformada de Hough probabilística (HoughLinesP) para detectar líneas rectas dentro de la imagen enmascarada. Se inicializa una lista vacía que almacenará los ángulos de las líneas detectadas.

***

```python

if lines is not None:
            for line in lines:
                for x1, y1, x2, y2 in line:
                    cv2.line(img_mask_color, (x1, y1), (x2, y2), (0, 255, 0), 2)
                    dx = x2 - x1
                    dy = y2 - y1
                    angle = 90.0 if dx == 0 else np.degrees(np.arctan2(dy, dx))
                    if angle < 0:
                        angle += 180
                    angulos.append(angle)

```
Si se detectan líneas, se recorren todas ellas, cada línea se dibuja en verde sobre la imagen con cv2.line(). Luego se calcula el ángulo de cada línea con respecto al eje horizontal usando atan2. Si la línea es vertical (dx == 0), se fuerza a 90 grados. Se ajusta el ángulo para que siempre esté entre 0 y 180 grados y se guarda en la lista angulos.

***

```python

promedio = np.mean(angulos)
            angulo_envio = 90  # Valor por defecto
            texto = ""

            if promedio == 90:
                texto = "Ángulo de conducción: 0° (recto)"
            elif promedio < 90:
                texto = f"Ángulo: {round(90 - promedio, 2)}° (izquierda)"
                angulo_envio = round(promedio)
            else:
                texto = f"Ángulo: {round(promedio - 90, 2)}° (derecha)"
                angulo_envio = round(promedio)

            cv2.putText(img_mask_color, texto, (30, 30), cv2.FONT_HERSHEY_SIMPLEX,
                        0.8, (255, 255, 255), 2, cv2.LINE_AA)

            # Enviar al Arduino
            if arduino:
                try:
                    arduino.write(f"{angulo_envio}\n".encode())
                    print(f"Ángulo enviado al Arduino: {angulo_envio}")
                except Exception as e:
                    print(f"Error al enviar al Arduino: {e}")

```
Se calcula el promedio de los ángulos detectados, si es exactamente 90°, se considera que la línea está recta. Si es menor, indica que se desvía a la izquierda, y si es mayor, a la derecha, se genera un texto descriptivo que se muestra en pantalla, y también se define el valor que se enviará al Arduino, este valor es enviado por el puerto serial, convirtiéndolo a texto y codificándolo. Si hay un error al enviar, se captura la excepción y se muestra.
***

```python

else:
            cv2.putText(img_mask_color, "No se detectaron líneas", (30, 30), cv2.FONT_HERSHEY_SIMPLEX,
                        0.8, (0, 0, 255), 2, cv2.LINE_AA)

        imagen_con_lineas = img_mask_color.copy()

```
Si no se detectaron líneas, se muestra un mensaje rojo en la imagen. Luego, la imagen resultante se guarda para mostrarla después si es necesario.

***

```python

cap.release()
#cv2.destroyAllWindows()
if arduino:
    arduino.close()

```
Una vez que se sale del bucle principal (por error en cámara o si se quiere terminar manualmente), se liberan los recursos: se cierra la cámara con release() y se cierra el puerto serial del Arduino si estaba abierto, las líneas comentadas de cv2.imshow y cv2.destroyAllWindows() normalmente mostrarían la imagen procesada en una ventana, pero están deshabilitadas.

***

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

## VIdeo muestra:

[Video muestra de recorrido de pista de mbot](https://drive.google.com/file/d/1a-ztOEXGLUjS-Iaat-_t_p4RijYB_sQN/view?usp=sharing)

## Conclusión:

El desarrollo de un sistema autónomo de seguidor de línea basado en visión por computadora utilizando una Raspberry Pi y un mBot Mega demostró la viabilidad y efectividad de combinar procesamiento de imagen en tiempo real con control embebido por UART, la implementación logró que el robot interpretara adecuadamente su entorno a través de la cámara, identificando líneas de guía y convirtiéndolas en decisiones de movimiento precisas, gracias a una lógica angular basada en el cálculo de ángulos a partir de transformadas de Hough y detección de bordes, el protocolo UART demostró ser una solución eficaz y sencilla para la transmisión de datos entre microcontroladores y sistemas embebidos, como MegaPi x1 y Raspberry Pi y para garantizar un funcionamiento correcto, fue fundamental asegurar la compatibilidad de los niveles de voltaje entre los dispositivos, así como configurar correctamente los parámetros de comunicación (baudrate, bits de datos, paridad y bits de parada), además de implementar rutinas de recepción confiables en el mBot Mega, incluyendo interrupciones y buffers de lectura.

El sistema fue capaz de operar de forma completamente autónoma, alimentado por una powerbank, y controlado remotamente a través de VNC Viewer, las pruebas demostraron una respuesta estable, con capacidad de tomar curvas y mantener la línea bajo condiciones normales de iluminación, los ajustes realizados durante la calibración, como la implementación de retardos para giros en curvas, el aumento de la velocidad de corrección y la mejora de los pequeños giros, fueron clave para lograr un desplazamiento más fluido y adaptado al entorno.
