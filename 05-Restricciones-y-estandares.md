# 5. Restricciones de diseño y estándares aplicados

## Restricciones identificadas

| Tipo | Restricción | Consecuencia en el diseño |
|---|---|---|
| Enunciado | CODESYS debe usar una aproximación **controlada por tiempo** | La llegada al extremo se simula con temporizadores TON. |
| Enunciado | OpenPLC debe usar una aproximación **controlada por sensores** | La llegada la confirman sensores IR reales. |
| Enunciado | Inicio y paro de emergencia desde HMI **y** con interruptores físicos | Botones en el HMI y pulsadores/final de carrera en la maqueta. |
| Física | Tamaño y costo del prototipo | Una sola banda bidireccional. |
| Física | Una mandarina por ciclo | El PLC no inicia un ciclo nuevo hasta terminar el actual. |
| Eléctrica | El ESP32 trabaja a **3.3 V** y sus entradas no toleran 5 V | Sensores FC-51 alimentados a 3.3 V; pull-ups de pulsadores a 3.3 V. |
| Eléctrica | En el firmware de OpenPLC para ESP32 las entradas se configuran **sin pull-up interno** | Resistencias pull-up externas de 10 kΩ en pulsadores y final de carrera. |
| Software | En el ESP32, OpenPLC no soporta bits de memoria `%MX` | El estado se expone por coils `%QX1.x` sin pin físico. |
| Cómputo | YOLOE + Laya en tiempo real requieren GPU | La visión corre en un PC con GPU NVIDIA; la cámara solo captura y envía video. |
| Navegador | `getUserMedia()` solo funciona en un contexto seguro | La aplicación de visión sirve HTTPS con un certificado autofirmado para la LAN. |
| Licencia | Laya Vision es CC BY-NC-SA 4.0 (no comercial) | Válido para el prototipo académico; para la planta habría que sustituirlo. |
| Software | La visión puede fallar o no responder | Alarmas de resultado inválido y de timeout; nunca se mueve sin un resultado válido y nuevo. |

## Estándares de ingeniería aplicados

| Estándar | Aplicación en el proyecto |
|---|---|
| **IEC 61131-3** — Lenguajes de programación de PLC | Programación en **LADDER (LD)**, bloques estándar TON, CTU, R_TRIG, comparadores y MOVE; tipos de datos y direcciones `%I`, `%Q`, `%M`. |
| **IEC 60204-1** — Equipo eléctrico de máquinas | Paro por contactos **normalmente cerrados** (falla segura); la emergencia tiene prioridad sobre toda orden de marcha; piloto rojo para anomalía/emergencia y verde para funcionamiento. |
| **ISO 13850** — Función de parada de emergencia | La emergencia queda **enclavada** hasta un rearme manual, y el **rearme no reinicia la máquina** (hace falta pulsar START de nuevo). |
| **Modbus Application Protocol / Modbus TCP** | Comunicación PC–PLC con coils y holding registers sobre TCP, puerto 502. |
| **UNECE FFV-14** — Calidad comercial de cítricos | Criterio de exportación por diámetro ecuatorial (mínimo 45 mm para mandarinas) y ausencia de defectos en la piel; guía el umbral de tamaño de la visión. |
| **Interlock de puente H** (buena práctica de control de motores) | Contacto NC del sentido contrario en cada rama del motor: nunca IN1 = IN2 = 1. |

Ver [Referencias](19-Referencias).
