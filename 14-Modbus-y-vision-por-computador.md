# 14. Visión por computador y comunicación con el PLC

**Repositorio del sistema de visión:** [github.com/Limao0521/VISION_MANDARINAS](https://github.com/Limao0521/VISION_MANDARINAS)

Esta sección se divide en tres páginas:

| Página | Contenido |
|---|---|
| **14. Visión y comunicación** (esta página) | Qué hace la visión, cómo se integra con el PLC y qué se implementó realmente |
| [14.1 Selección del modelo de visión](14-1-Seleccion-del-modelo-de-vision) | Comparación medida de YOLOE-26n-seg y Grounded SAM 2 (benchmark zero-shot) |
| [14.2 Sistema de visión en tiempo real](14-2-Sistema-de-vision-en-tiempo-real) | La aplicación final: YOLOE + ByteTrack + detector de manchas + Laya Vision, web, Modbus TCP, pruebas |

## Qué hace la visión

Cada mandarina que pasa bajo la cámara recibe una **decisión única y definitiva**:

```text
EXPORT  = superficie buena (sin manchas)  Y  tamaño grande
LOCAL   = en cualquier otro caso (también si la visión no pudo evaluar la fruta: fail-safe)
```

Es el mismo criterio de los operarios de Fruver 1A (exportación = grande y sin manchas), pero medido:
- **Tamaño:** diámetro calculado desde la máscara de segmentación (sin IA), convertible a mm con la geometría de la cámara.
- **Superficie:** combinación de un detector determinista de manchas oscuras (70 %) y del modelo de visión-lenguaje Laya Vision (30 %).

```mermaid
flowchart LR
    CAM[Cámara del celular<br/>o webcam] -- JPEG por WebSocket seguro --> YOLO[YOLOE-26n-seg<br/>detección + máscara]
    YOLO --> BT[ByteTrack<br/>ID por fruta]
    BT --> SEL[3 mejores recortes<br/>por fruta]
    SEL --> SIZE[Tamaño<br/>máscara → diámetro]
    SEL --> Q[Calidad<br/>manchas 70 % + Laya 30 %]
    SIZE --> DEC{EXPORT si<br/>calidad ≥ 0.5 Y grande}
    Q --> DEC
    DEC --> OUT[Decisión latched<br/>EXPORT / LOCAL]
    OUT --> MB[Servidor Modbus TCP :502]
    OUT --> LOG[CSV + recortes]
    OUT --> WEB[Panel web]
```

## Principio de diseño: la visión informa, el control decide

La visión **nunca activa el motor directamente**. Publica una decisión y el controlador de la banda la ejecuta, aplicando sus propias condiciones de seguridad. Por eso la interfaz de la visión está encapsulada en una sola clase (`integrations/codesys_modbus.py`) con cuatro métodos (`publish`, `set_fruit_present`, `set_ready`, `frame_tick`). Cambiar de protocolo (OPC-UA, MQTT, TCP simple) solo exige escribir otra clase con esos métodos.

## Estado real de la integración

> **Aclaración importante.** Por falta de tiempo, el LADDER de OpenPLC ([página 12](12-LADDER-OpenPLC)) **no se cargó en el ESP32** del prototipo. La maqueta física funciona con un **firmware Arduino** (`motor_clasificador.ino`), que controla el motor según la clase recibida por Wi-Fi. La tabla resume qué está implementado y qué está diseñado.

| Enlace | Estado | Detalle |
|---|---|---|
| Visión → **servidor Modbus TCP** (puerto 502) | ✅ Implementado y probado con un cliente que se comporta como PLC | Mapa de coils/registros y handshake con ACK más abajo. Pensado para que **CODESYS** actúe como Modbus TCP Master. |
| Firmware ESP32 `motor_clasificador.ino` (TCP 8080, comandos `E`/`L`/`S`) | ✅ Implementado en la maqueta | Mueve la banda hacia EXPORT o LOCAL con rampa de velocidad. Detalle en [13. Prototipo físico](13-Prototipo-fisico#firmware-del-prototipo-motor_clasificadorino). |
| PC → ESP32 (envío de `E`/`L` según la decisión) | ✏️ **COMPLETAR** | El repositorio no incluye el cliente TCP que envía la decisión al puerto 8080. Indicar cómo se hizo en la demo (script aparte, terminal TCP, etc.) y agregarlo al repo. |
| CODESYS ↔ visión por Modbus | ✏️ **COMPLETAR** (¿se conectó?) | El proyecto CODESYS usa botones del HMI para simular el resultado de la visión ([página 10](10-HMI-CODESYS)). La configuración para conectarlo de verdad está en [14.2](14-2-Sistema-de-vision-en-tiempo-real#configuración-en-codesys-v35). |
| ESP32 con OpenPLC ↔ visión por Modbus (`CV_Result` + `CV_ID`) | 🟡 Diseñado, no desplegado | Mapa y handshake de diseño más abajo. |

## Interfaz implementada: servidor Modbus TCP de la visión

El PC de visión es el **servidor (slave)** y el PLC es el **cliente (master)**. El servidor está escrito sobre `asyncio`, sin librerías externas. Soporta FC1–FC6, FC15, FC16 y FC23, y acepta cualquier Unit ID (se documenta el 1).

### Coils (FC1; también legibles como Discrete Inputs con FC2)

| Dirección | Señal | Escribe | Significado |
|---|---|---|---|
| 0 | `SYSTEM_READY` | Visión | Modelos cargados y recibiendo video (frame en los últimos 2 s) |
| 1 | `FRUIT_PRESENT` | Visión | Hay al menos una mandarina en la imagen |
| 2 | `DECISION_VALID` | Visión | Hay una decisión nueva sin reconocer |
| 3 | `EXPORT` | Visión | La decisión presentada es EXPORT |
| 4 | `LOCAL` | Visión | La decisión presentada es LOCAL |
| 8 | `PLC_ACK` | **PLC** | Reconocimiento por flanco 0→1 (el PLC lo vuelve a 0) |

### Holding registers (FC3; también como Input Registers con FC4)

| Dirección | Registro | Escribe | Significado |
|---|---|---|---|
| 0 | `TRACK_ID` | Visión | ID de la fruta (mod 65536) |
| 1 | `DECISION_CODE` | Visión | 0 ninguna · 1 EXPORT · 2 LOCAL |
| 2 | `GOOD_PROBABILITY` | Visión | P_GOOD combinado × 1000 |
| 3 | `DIAMETER_PX` | Visión | Diámetro en píxeles |
| 4 | `DIAMETER_MM_X10` | Visión | Diámetro en mm × 10 |
| 5 | `DECISION_SEQUENCE` | Visión | 1…65535, +1 por cada decisión presentada |
| 6 | `HEARTBEAT` | Visión | +1 cada 500 ms (watchdog del PLC) |
| 7 | `QUEUE_LENGTH` | Visión | Decisiones esperando su turno |
| 8 | `ACK_SEQUENCE` | **PLC** | El PLC copia aquí `DECISION_SEQUENCE` para reconocer (método recomendado) |
| 9 / 10 | `EXPORT_COUNT` / `LOCAL_COUNT` | Visión | Contadores de la visión |
| 11 | `LAYA_GOOD_X1000` | Visión | P(GOOD) solo de Laya × 1000 |
| 12 | `SPOT_RATIO_X1000` | Visión | Fracción manchada × 1000 |

Solo se aceptan escrituras en el coil 8 y el registro 8. Cualquier otra escritura responde con la **excepción Modbus 02** (dirección ilegal), así el PLC no puede corromper los datos de la visión.

### Handshake: ninguna fruta se pierde

```mermaid
sequenceDiagram
    participant V as Visión (servidor Modbus)
    participant P as PLC (cliente Modbus)
    V->>V: Decide fruta → cola FIFO (hasta 1024)
    V->>V: Escribe TRACK_ID, CODE, P_GOOD, diámetro, SEQ+1, EXPORT/LOCAL
    V->>V: DECISION_VALID = 1 (se escribe al final)
    loop cada 50 ms
        P->>V: Lee coils 0–4 y registros 0–12
    end
    P->>P: VALID = 1 y SEQ ≠ última procesada → ejecuta
    P->>V: Escribe ACK_SEQUENCE = SEQ
    V->>V: VALID = 0, EXPORT = LOCAL = 0, CODE = 0
    V->>V: 100 ms después presenta la siguiente de la cola
```

1. `DECISION_VALID` se escribe **después** de los datos, así el PLC nunca lee una decisión a medias.
2. La decisión queda **enclavada (latched)** hasta que el PLC la reconoce. No importa si el PLC lee más lento que la visión.
3. `DECISION_SEQUENCE` hace el reconocimiento idempotente: el PLC solo procesa una secuencia distinta de la última.
4. `HEARTBEAT` permite al PLC detectar una visión colgada (watchdog de 2 s en el ejemplo para CODESYS).

**Validación:** `python tests/plc_client_test.py --selftest` levanta un servidor, publica 6 decisiones en ráfaga y un cliente tipo PLC las lee y reconoce. Resultado de la ejecución del 28-sep-2026 (Python 3, pymodbus 3.x), con los dos modos de ACK:

```text
PLC <- SEQ=1 TRACK=100 EXPORT PGOOD=0.900 DIAM_PX=120 DIAM_MM=40.0 QUEUE=5 HB=1 READY=1
PLC <- SEQ=2 TRACK=101 LOCAL PGOOD=0.800 DIAM_PX=121 DIAM_MM=41.0 QUEUE=4 HB=2 READY=1
...
PLC <- SEQ=6 TRACK=105 LOCAL PGOOD=0.400 DIAM_PX=125 DIAM_MM=45.0 QUEUE=0 HB=4 READY=1
SELFTEST OK (seq): 6/6 decisiones en orden, sin perdidas; escrituras invalidas rechazadas.
SELFTEST OK (coil): 6/6 decisiones en orden, sin perdidas; escrituras invalidas rechazadas.
```

## Interfaz diseñada: visión → ESP32 con OpenPLC (no desplegada)

Diseño para cuando el LADDER de la [página 12](12-LADDER-OpenPLC) se cargue en el ESP32. Aquí los roles se invierten: el **ESP32 es el servidor Modbus** y un script Python del PC es el cliente. El mapa se verificó en el código fuente del firmware que genera OpenPLC Editor 4.2.1 para el ESP32 (coils = `%QX`; holding registers 0–31 = `%QW0–31`; 32–51 = `%MW0–19`).

| Dato | Variable PLC | Tipo Modbus | Dirección | Acceso desde Python |
|---|---|---|---|---|
| SystemActive / CycleActive | `%QX1.0` / `%QX1.1` | Coil | 8 / 9 | Lectura |
| **Listo_CV** | `%QX1.2` | Coil | **10** | Lectura (dispara la clasificación) |
| Alarm / EmergencyStop | `%QX1.3` / `%QX1.4` | Coil | 11 / 12 | Lectura |
| **CV_Result** | `%MW0` | Holding register | **32** | Escritura (1 export, 2 local, 3 error) |
| **CV_ID** | `%MW1` | Holding register | **33** | Escritura |
| Totales, cajas y mandarinas por caja | `%MW2–7` | Holding register | 34–39 | Lectura |

Handshake de diseño: el PLC activa `Listo_CV` con la mandarina en el centro. Python escribe `[CV_Result, CV_ID]` en una sola operación (FC16). El PLC solo acepta un `CV_ID` nuevo, y si no recibe respuesta en 10 s genera la alarma de timeout.

Para unirlo con la aplicación de visión bastaría con una clase `OpenPlcClient(PlcInterface)` que, en `publish(decision)`, espere `Listo_CV = 1` y escriba `[decision.code, cv_id]` en el registro 32.

## Red

| Dato | Valor |
|---|---|
| Red | Hotspot del celular, 2.4 GHz (el ESP32 no usa 5 GHz) |
| IP estática del ESP32 (firmware) | `192.168.43.200` (gateway `192.168.43.1`, máscara `255.255.255.0`) |
| Puerto del firmware ESP32 | TCP **8080** |
| Web de la visión | HTTPS **8443** (`https://IP_DEL_PC:8443`) |
| Modbus TCP de la visión | **502** |
| IP del PC de visión | ✏️ **COMPLETAR** |
