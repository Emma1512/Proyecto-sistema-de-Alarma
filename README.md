# Sistema de alarma: puerta de seguridad con control de acceso y monitoreo IoT

Trabajo de Laboratorio Final de **Arquitectura de Sistemas de Elaboración de Datos II**, Universidad Nacional de Avellaneda (UNDAV), 2.º cuatrimestre 2026.

Prototipo de una puerta de seguridad automatizada con control de acceso por teclado y detección de intrusos con dos sensores (micrófono y ultrasonido). Está formado por dos nodos:

- **ESP32 central**: lee los sensores y el teclado, acciona el LED, el buzzer y el servo de la puerta, y ejecuta la lógica de control como una **máquina de estados finitos**.
- **ESP32-CAM**: al recibir un pulso del nodo central saca una foto, la guarda en una tarjeta microSD y la publica en un servidor web local.

## Características

- **Detección de intrusos con dos sensores**
  - Micrófono: dispara cuando la amplitud pico a pico (ventana de 50 ms) supera el **doble del ruido de fondo** medido al armar.
  - Ultrasonido (HC-SR04): dispara cuando la distancia cambia **5 cm o más** respecto de la referencia, confirmado en **3 lecturas seguidas y en el mismo sentido**.
- **Control de acceso con teclado 4x4**: una misma clave arma el sistema, lo desarma y silencia la alarma, según el estado.
- **Puerta con servomotor**: al desarmar sin alarma previa se abre 5 segundos y se cierra sola. Si el desarme ocurre después de una alarma, la puerta queda cerrada.
- **Señalización local**: LED fijo y buzzer continuo durante la alarma, y pitidos de confirmación al armar y desarmar.
- **Evidencia fotográfica**: la ESP32-CAM guarda cada foto en la microSD y la muestra en una página web de la red local.
- **Sin interrupciones de hardware**: los eventos se detectan por sondeo y con temporizadores basados en `millis()`.

## Arquitectura

```mermaid
flowchart LR
  T[Teclado 4x4] --> C
  M[Micrófono] --> C
  U[HC-SR04] --> C
  C[ESP32 central] --> A[LED y buzzer]
  C --> S[Servo de la puerta]
  C -- pulso de 300 ms --> CAM[ESP32-CAM]
  CAM --> SD[(microSD)]
  CAM --> W[Servidor web local]
```

La comunicación entre los dos nodos es una única línea digital (un pulso de 300 ms) más una tierra común. El nodo central no depende de la cámara para funcionar.

## Máquina de estados

El firmware del ESP32 central tiene tres estados (`DESARMADO`, `ARMADO` y `ALARMA`) y un tramo transitorio de calibración que se ejecuta dentro de `armar()`.

```mermaid
stateDiagram-v2
    [*] --> DESARMADO: al encender
    DESARMADO --> ARMADO: clave correcta, calibra los sensores
    ARMADO --> ALARMA: ruido o cambio de distancia
    ARMADO --> DESARMADO: clave correcta, abre la puerta 5 s
    ALARMA --> DESARMADO: clave correcta, la puerta queda cerrada
```

| Desde | Evento | Hacia | Acciones |
|---|---|---|---|
| `DESARMADO` | Clave correcta y `#` | `ARMADO` | Cierra la puerta si estaba abierta, 1 pitido, pausa de 1,5 s, calibra ruido y distancia y da 3 pitidos |
| `ARMADO` | Ruido sobre el umbral, o cambio de distancia sostenido | `ALARMA` | Enciende LED y buzzer y manda un pulso de 300 ms a la ESP32-CAM |
| `ARMADO` | Clave correcta | `DESARMADO` | 1 pitido; la puerta se abre 5 s y se cierra sola |
| `ALARMA` | Clave correcta (o `r` por el Monitor Serie) | `DESARMADO` | Apaga LED y buzzer; la puerta permanece cerrada |

Una clave incorrecta no cambia el estado. En `DESARMADO` suena un pitido largo. En `ARMADO` no suena nada, para que el buzzer no active el micrófono.

### Calibración

Al armar, el sistema mide durante 3 s el máximo del ruido de fondo y fija el umbral en el doble de ese valor. Después toma 11 muestras de distancia y usa la **mediana** como referencia. Con las constantes actuales el proceso completo dura entre 6 y 7 s (estimación teórica), y durante ese tiempo el sistema no vigila.

### Máquinas auxiliares

- **Puerta** (`CERRADA` o `ABIERTA`): pasa a abierta solo al desarmar sin alarma previa. Vuelve a cerrada cuando vence el temporizador de 5 s o cuando se arma el sistema. Después de cerrar, el servo se desconecta (`detach`) para que no vibre ni meta ruido al micrófono.
- **Pin de la cámara** (`LIBRE` o `ACTIVO`): al arrancar queda como entrada para no interferir con la microSD de la ESP32-CAM mientras inicia. Pasa a salida en nivel bajo a los 30 s o en el primer disparo.
- **Entrada de clave**: buffer de hasta 8 caracteres; `#` confirma y `C` borra.

### Reglas de prioridad

- La clave tiene prioridad sobre los sensores: si se completó una clave durante la medición, `vigilar()` sale sin evaluar el ruido.
- El sonido se evalúa antes que la distancia, y cualquiera de los dos dispara la alarma.
- En `ALARMA` el sistema deja de leer los sensores y solo espera la clave.

## Hardware

| Componente | Detalle |
|---|---|
| ESP32 (NodeMCU, ESP-WROOM-32) | Controlador central |
| ESP32-CAM (AI Thinker) | Cámara, con tarjeta microSD |
| Módulo sensor de sonido | Micrófono electret con salida analógica (A0) |
| Sensor ultrasónico HC-SR04 | Con divisor resistivo en `ECHO` (entrega 5 V y el ESP32 trabaja a 3,3 V) |
| Teclado matricial de membrana 4x4 | 8 pines |
| Servomotor 9g (SG90) | Acciona la puerta |
| LED y buzzer activo | Cada uno con una resistencia de 220 Ω en serie |
| Fuente externa de 5 V | En el proyecto, una fuente ATX |
| Protoboard y cables | |

## Conexiones

### ESP32 central

| Componente | Terminal | Destino |
|---|---|---|
| Micrófono | VCC | 3,3 V |
| Micrófono | GND | GND |
| Micrófono | A0 | GPIO 34 |
| HC-SR04 | VCC | 5 V |
| HC-SR04 | GND | GND |
| HC-SR04 | TRIG | GPIO 16 |
| HC-SR04 | ECHO | GPIO 17 (con divisor resistivo) |
| LED | Ánodo | Resistencia de 220 Ω y GPIO 18 |
| LED | Cátodo | GND |
| Buzzer activo | Positivo | Resistencia de 220 Ω y GPIO 27 |
| Buzzer activo | Negativo | GND |
| Servo | Señal | GPIO 19 |
| Servo | VCC | 5 V de la fuente externa |
| Servo | GND | GND |
| ESP32-CAM | IO12 (señal de captura) | GPIO 33 |

### Teclado 4x4

Pines del conector de izquierda a derecha, con las teclas hacia arriba:

| Pin del teclado | Cable | GPIO |
|---|---|---|
| 1 | Rojo | 13 |
| 2 | Naranja | 14 |
| 3 | Amarillo | 21 |
| 4 | Verde | 22 |
| 5 | Azul | 23 |
| 6 | Gris | 25 |
| 7 | Blanco | 26 |
| 8 | Negro | 32 |

En el código, las filas son `{32, 26, 25, 23}` y las columnas `{22, 21, 14, 13}`. El teclado no necesita alimentación.

### ESP32-CAM y alimentación

| Terminal | Destino |
|---|---|
| 5V | Fuente externa de 5 V |
| GND | GND común |
| IO12 | GPIO 33 del ESP32 central |

El ESP32 central se alimenta por USB o con un cargador. La ESP32-CAM, el HC-SR04 y el servo se alimentan desde la fuente externa de 5 V, y **todos los GND están unidos**. La ESP32-CAM consume picos altos al transmitir por Wi-Fi: con una alimentación débil se reinicia (brownout).

## Software

### Requisitos

- Arduino IDE 2.x con el paquete de placas **esp32** de Espressif.
- Librerías: **Keypad** (Mark Stanley y Alexander Brevig) y **ESP32Servo** (Kevin Harrington).
- Placa del nodo central: `ESP32 Dev Module`.
- Placa de la cámara: `AI Thinker ESP32-CAM`, con esquema de particiones `Huge APP`.

### Carga del firmware del ESP32 central

1. Abrir `Codigo_Final_Sist_ALarma.ino` en el Arduino IDE.
2. Elegir la placa `ESP32 Dev Module` y el puerto correspondiente.
3. Cargar el programa. Si aparece `Wrong boot mode detected`, mantener apretado el botón **BOOT** mientras se muestra `Connecting.....`.
4. Abrir el Monitor Serie a **115200** baudios para ver los mensajes del sistema.

### Parámetros configurables

Se encuentran al comienzo del archivo `.ino`.

| Constante | Valor | Descripción |
|---|---|---|
| `CLAVE` | `"2859"` | Clave de acceso. Conviene cambiarla |
| `TECLAS_IGNORADAS` | `"147*"` | Teclas ignoradas por una columna poco confiable del teclado usado |
| `TECLA_BORRAR` | `'C'` | Borra la clave que se está escribiendo |
| `PAUSA_ANTES_CALIBRAR_MS` | 1500 | Pausa antes de calibrar |
| `CALIBRACION_MS` | 3000 | Duración de la medición del ruido de fondo |
| `FACTOR_UMBRAL` | 2.0 | Umbral de sonido = factor por el máximo del ruido de fondo |
| `VENTANA_MS` | 50 | Ventana de medición de la amplitud |
| `CAMBIO_DISTANCIA_CM` | 5.0 | Cambio mínimo de distancia respecto de la referencia |
| `LECTURAS_CONFIRMAR_US` | 3 | Lecturas seguidas, en el mismo sentido, que confirman el cambio |
| `MUESTRAS_BASE` | 11 | Muestras de distancia para la referencia (se usa la mediana) |
| `ANGULO_CERRADO` / `ANGULO_ABIERTO` | 90 / 180 | Posiciones del servo |
| `TIEMPO_PUERTA_ABIERTA_MS` | 5000 | Tiempo que queda abierta la puerta |
| `PULSO_CAM_MS` | 300 | Duración del pulso de disparo a la cámara |
| `ESPERA_CAMARA_MS` | 30000 | Tiempo que el pin de la cámara queda libre al arrancar |
| `BUZZER_HASTA_DESACTIVAR` | `true` | `true`: suena hasta ingresar la clave. `false`: suena `TIEMPO_BUZZER_MS` |
| `DEPURAR_US` | `false` | `true`: imprime cada lectura del ultrasónico |

## Uso

1. Al encender, el sistema queda en `DESARMADO`.
2. Ingresar la clave y `#` para **armar**. Se escucha 1 pitido corto: hay que quedarse quieto y en silencio mientras calibra. Cuando suenan **3 pitidos cortos**, el sistema está armado y vigilando.
3. Si un sensor detecta una intrusión, se enciende el LED, suena el buzzer y la cámara saca una foto.
4. Ingresar la clave y `#` para **desactivar la alarma**. La puerta permanece cerrada.
5. Con el sistema armado y sin alarma, ingresar la clave y `#` **desarma** y abre la puerta 5 segundos.

Si se escribe mal la clave, `C` borra lo ingresado. Con la alarma sonando, enviar `r` por el Monitor Serie también la desactiva.

| Sonido | Significado |
|---|---|
| 1 pitido corto | Clave aceptada al armar, calibrando |
| 3 pitidos cortos | Sistema armado |
| 1 pitido medio | Sistema desarmado |
| 1 pitido largo | Clave incorrecta con el sistema desarmado |
| Buzzer continuo y LED fijo | Alarma |

## ESP32-CAM

El firmware de la cámara parte del ejemplo `CameraWebServer` de Espressif. Al detectar el pulso del nodo central:

1. Saca una foto y la guarda en la microSD como `foto_N.jpg`, con un contador que continúa a partir de las fotos existentes.
2. Publica una página web local con la última foto y los enlaces a las anteriores (puerto 8080).
3. El video en vivo se ve con la interfaz del ejemplo `CameraWebServer`.

Funciona en modo **AP + estación**: crea su propia red Wi-Fi (`Camara-Alarma`, con dirección fija `192.168.4.1`) y, si encuentra una red conocida, también se conecta a ella.

| Recurso | Dirección |
|---|---|
| Fotos de alarma | `http://192.168.4.1:8080` |
| Video en vivo | `http://192.168.4.1` |
| Por nombre (si la red lo permite) | `http://camara.local:8080` |

Las credenciales de las redes se configuran en el código de la cámara. No las subas al repositorio.

El servidor usa HTTP sin cifrar y sin autenticación: está pensado para una red local privada, donde la única protección es la clave del Wi-Fi.

## Decisiones de diseño y limitaciones

- **Teclado:** una columna del teclado utilizado es poco confiable, por lo que `1`, `4`, `7` y `*` se ignoran y la clave no las usa.
- **Sensor PIR descartado:** se probó un HC-SR501, que mantuvo la salida en nivel alto de forma permanente en todas las pruebas, y se excluyó de la arquitectura final.
- **Bloqueos cortos:** las transiciones usan `delay()` de forma deliberada (dar tiempo al servo, separar pitidos, dejar que el ambiente se calme). Mientras dura una transición el sistema no vigila.
- **Estado volátil:** si se corta la energía, el sistema vuelve a arrancar en `DESARMADO`.
- **Clave en el código:** la clave está definida como constante en el firmware.
- **Seguridad de la cámara:** HTTP sin cifrado ni usuario y contraseña.

## Mejoras a futuro

- Sistema de alimentación ininterrumpida con baterías de litio (TP4056 y celdas 18650) y un elevador de tensión.
- HTTPS con certificados autofirmados y autenticación en el servidor web.
- Reconocimiento facial en la ESP32-CAM con las librerías ESP-WHO de Espressif.
- Registro y estadísticas de ingresos, falsas alarmas e intromisiones.

## Autores

- Fusaro Joel
- Pietrella Emma
- López Camila Marisol
- Ponce Brisa

Docente: Ing. Matías Loiseau. Universidad Nacional de Avellaneda, Departamento de Tecnología y Administración.
