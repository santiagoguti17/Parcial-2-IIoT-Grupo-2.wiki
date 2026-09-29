# 4. Arquitectura propuesta

## Vista general

```mermaid
flowchart LR
    subgraph PC["PC (Python)"]
        CAM[Cámara] --> CV[Modelo de visión<br/>por computador]
        CV --> MB[Cliente Modbus TCP<br/>pymodbus]
    end
    subgraph PLC["ESP32 + OpenPLC (LADDER)"]
        SRV[Servidor Modbus TCP<br/>puerto 502]
        LOG[Lógica LADDER]
        SRV <--> LOG
    end
    MB <-- "Wi-Fi (hotspot)" --> SRV
    IRC[IR Centro] --> LOG
    IRL[IR Local] --> LOG
    IRE[IR Export] --> LOG
    BTN[START · STOP · E-STOP] --> LOG
    LOG --> L298N[Puente H L298N] --> MOT((Motor DC<br/>banda))
    LOG --> PIL[Piloto verde · Piloto rojo]
```

> El diagrama anterior es la **arquitectura de diseño**. Lo implementado para la entrega se resume en [Estado de implementación](#estado-de-implementación).

## Dos implementaciones de la misma lógica

| | CODESYS | OpenPLC |
|---|---|---|
| Objetivo | Simular y demostrar el proceso + HMI | Prototipo físico funcional |
| Aproximación | **Controlada por tiempo** | **Controlada por sensores** |
| Llegada al extremo | Temporizador TON (5 s) | Sensor IR real |
| Sensor central | Botón del HMI "Colocar mandarina" | Sensor IR FC-51 |
| Resultado de visión | Botones del HMI (1/2/3) | Python por Modbus TCP (`CV_Result` + `CV_ID`) |
| Interfaz de operador | HMI en CODESYS Visualization | Pulsadores físicos y pilotos LED |

La lógica común (marcha/paro, ciclo, decisión, interlock, alarmas y contadores) es la misma en las dos. Solo cambian los eventos que en simulación se generan por tiempo o desde el HMI.

## Decisiones de diseño

| Decisión | Justificación |
|---|---|
| **Una banda bidireccional** en lugar de dos líneas | Reduce tamaño, costo y número de motores del prototipo; un solo punto de clasificación en el centro. |
| **Visión por computador** en lugar de selección manual | Clasificación automática y repetible; aplica conceptos de IIoT y nuevas tendencias. |
| **La visión solo informa; el PLC decide** | La seguridad no depende del PC: el PLC valida estado, emergencia, alarmas e interlock antes de mover. |
| **Modbus TCP** | Protocolo industrial abierto, soportado de forma nativa por OpenPLC en el ESP32 por Wi-Fi. |
| **Handshake con `Listo_CV` + `CV_ID`** | Python solo clasifica cuando el PLC está listo, y el PLC solo acepta resultados nuevos. |
| **Conteo de cajas por división (total ÷ 50)** | Una caja = 50 mandarinas, sin necesidad de sensores de caja en el prototipo. |
| **Contactos NC en STOP y E-STOP** | Falla segura: un cable cortado se interpreta como "pulsado" y detiene el sistema. |
| **Visión = YOLOE-26n-seg + detector de manchas + Laya Vision** | Elegida con un benchmark medido: YOLOE da 25–33 FPS con máscara y tracking; su clasificación zero-shot no sirve, así que la calidad se evalúa con manchas + Laya (97 % de limpias aceptadas y 90 % de manchadas rechazadas en nuestras frutas). Ver [14.1](14-1-Seleccion-del-modelo-de-vision). |
| **Decisión latched con fail-safe a LOCAL** | Una fruta recibe una sola decisión; si la inspección falla nunca se exporta. |

## Estado de implementación

```mermaid
flowchart LR
    CEL[Cámara del celular] -- "HTTPS / WebSocket" --> APP
    subgraph PC["PC con GPU (VISION_MANDARINAS)"]
        APP[YOLOE-26n-seg + ByteTrack<br/>manchas + Laya Vision] --> MBS[Servidor Modbus TCP :502]
    end
    MBS -. "diseñado: CODESYS como master" .-> CS[CODESYS]
    PC -- "TCP :8080 · E / L / S" --> ESP[ESP32<br/>motor_clasificador.ino]
    ESP --> L298N[L298N canal B] --> MOT((Motor banda))
```

| Bloque | Estado |
|---|---|
| LADDER + HMI en CODESYS (simulación por tiempo) | Implementado ([9](09-LADDER-CODESYS), [10](10-HMI-CODESYS)) |
| Visión por computador en tiempo real | Implementada ([14.2](14-2-Sistema-de-vision-en-tiempo-real)) |
| Servidor Modbus TCP de la visión + handshake | Implementado y probado con un cliente tipo PLC ([14](14-Modbus-y-vision-por-computador)) |
| ESP32 moviendo la banda según la clase | Implementado con firmware Arduino ([13](13-Prototipo-fisico#firmware-del-prototipo-motor_clasificadorino)) |
| LADDER OpenPLC en el ESP32, sensores IR, pulsadores y pilotos físicos | Diseñado ([12](12-LADDER-OpenPLC), [7](07-Diagrama-electrico)); **no desplegado** por falta de tiempo |
