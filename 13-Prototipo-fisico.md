# 13. Prototipo físico (maqueta)

> ✏️ **COMPLETAR:** fotos de la maqueta (vista general, tablero de control, sensores, banda, cajas):
> `![Maqueta](images/maqueta_general.jpg)`

## Lista de materiales

| Cant. | Componente | Función |
|---|---|---|
| 1 | ESP32-WROOM DevKit 30 pines (USB CP2102) | Controlador de la banda (firmware Arduino con servidor TCP por Wi-Fi; diseño OpenPLC pendiente) |
| 1 | Módulo puente H L298N | Control del motor en los dos sentidos |
| 1 | Motor DC | Mueve la banda transportadora |
| 1 | Batería 7.4 V 800 mAh (5.92 Wh) + interruptor | Alimentación del motor |
| 3 | Sensor IR FC-51 | Presencia en el centro y llegada a cada extremo |
| 2 | Pulsador NC | START y STOP |
| 1 | Final de carrera (COM/NC) | Parada de emergencia |
| 2 | LED (verde, rojo) + resistencias 220 Ω | Pilotos de funcionamiento y anomalía |
| 3 | Resistencias 10 kΩ | Pull-up de START, STOP y E-STOP |
| 1 | Celular (cámara) + PC con GPU NVIDIA | Visión por computador ([14.2](14-2-Sistema-de-vision-en-tiempo-real)) |
| — | Estructura de la banda y dos cajas/zonas de recepción | Mecánica |
| — | Protoboard, cables | Conexiones |

✏️ **COMPLETAR:** materiales de la estructura (madera, MDF, impresión 3D…), dimensiones de la banda y modelo o características del motor.

## Firmware del prototipo: `motor_clasificador.ino`

Por falta de tiempo, el ESP32 de la maqueta **no ejecuta OpenPLC**. Ejecuta un firmware Arduino (núcleo Arduino-ESP32 3.x, por el uso de `ledcAttach`) incluido en el [repositorio de visión](https://github.com/Limao0521/VISION_MANDARINAS/blob/main/motor_clasificador.ino). El LADDER de OpenPLC ([página 12](12-LADDER-OpenPLC)) queda diseñado para una siguiente versión.

### Funcionamiento

```mermaid
stateDiagram-v2
    [*] --> Detenido
    Detenido --> HaciaExport: recibe 'E'
    Detenido --> HaciaLocal: recibe 'L'
    HaciaExport --> Frenando: recibe 'L'
    HaciaLocal --> Frenando: recibe 'E'
    Frenando --> HaciaExport: PWM = 0, aplica sentido EXPORT
    Frenando --> HaciaLocal: PWM = 0, aplica sentido LOCAL
    HaciaExport --> Detenido: 'S', cliente desconectado o Wi-Fi perdido
    HaciaLocal --> Detenido: 'S', cliente desconectado o Wi-Fi perdido
```

| Aspecto | Implementación |
|---|---|
| Red | Wi-Fi en modo estación contra el hotspot, **IP estática** `192.168.43.200` |
| Comunicación | **Servidor TCP en el puerto 8080**, un cliente a la vez. Protocolo de un carácter: `E` = EXPORT, `L` = LOCAL, `S` = detener (se aceptan también en minúscula; cualquier otro carácter se ignora) |
| Motor | Canal B del L298N: `IN3` = GPIO 4, `IN4` = GPIO 5, `ENB` = GPIO 21 (PWM 5 kHz, 8 bits) |
| Sentido | EXPORT: IN3 = 1, IN4 = 0 · LOCAL: IN3 = 0, IN4 = 1 · detenido: IN3 = IN4 = 0. Nunca IN3 = IN4 = 1 |
| Rampa | Sube o baja el PWM 5 unidades cada 15 ms hasta la velocidad de crucero 200/255 (≈ 0.6 s de 0 a crucero) |
| Inversión segura | Si llega el sentido contrario, **primero frena hasta 0** y solo entonces invierte el puente H (evita la reversa brusca) |
| Falla segura | Si se desconecta el cliente (el PC) o se pierde el Wi-Fi, la banda **se detiene** |
| Sensores FC-51 | Previstos en GPIO 18, 19 y 23, **aún no conectados** en el firmware |

### Diferencias con el diseño OpenPLC

| Diseño ([7](07-Diagrama-electrico), [12](12-LADDER-OpenPLC)) | Firmware actual |
|---|---|
| Puente H canal A: IN1 = GPIO 18, IN2 = GPIO 19, ENA = GPIO 21 | Canal B: IN3 = GPIO 4, IN4 = GPIO 5, ENB = GPIO 21 |
| El motor se detiene cuando el sensor IR del extremo detecta la mandarina | El motor sigue girando en el sentido de la última clase hasta recibir `S` u otra clase |
| START, STOP y E-STOP físicos; pilotos verde y rojo | No implementados en el firmware |
| Conteo de mandarinas y cajas en el PLC | El conteo lo lleva la visión (`EXPORT_COUNT`, `LOCAL_COUNT`) |
| Alarmas de timeout y de resultado inválido | Solo la parada por desconexión o pérdida de Wi-Fi |

> GPIO 5 es un pin de arranque (*strapping*) del ESP32. Funciona como salida, pero conviene moverlo a otro pin en la siguiente versión.

✏️ **COMPLETAR:** cómo envía el PC los comandos `E`/`L` al puerto 8080 durante la demo (el repositorio de visión no incluye ese cliente).

## Tabla de pines
Ver [Diagrama eléctrico](07-Diagrama-electrico) (diseño OpenPLC) y la sección anterior (firmware actual).

## Montaje paso a paso (resumen)
1. Estructura de la banda con el motor y los tres sensores: uno en el centro y uno en cada extremo.
2. Tablero de control: ESP32, L298N, pulsadores, final de carrera y LEDs.
3. Cableado con **tierra común**; el L298N se alimenta con la batería y su lógica desde VIN del ESP32.
4. Calibración del potenciómetro de cada FC-51 para detectar la mandarina y no la banda vacía.
5. Carga del firmware `motor_clasificador.ino` desde el IDE de Arduino y configuración del Wi-Fi (SSID del hotspot e IP estática).
6. Prueba incremental: LED → sensores → START/STOP → E-STOP → un sentido → los dos sentidos e interlock → sensores de extremo → contadores → Modbus → visión.

## Parámetros ajustados en el prototipo
| Parámetro | Valor inicial | Valor final |
|---|---|---|
| Timeout de movimiento | 8 s | ✏️ (≈ 2 × recorrido medido) |
| Timeout de visión | 10 s | ✏️ |
| Tiempo de descarga | 1 s | ✏️ |
| Recorrido centro → extremo medido | — | ✏️ |
