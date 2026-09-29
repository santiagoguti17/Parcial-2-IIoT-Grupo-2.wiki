# 15. Validación física

> El prototipo se validó con el firmware `motor_clasificador.ino` y el sistema de visión ([13](13-Prototipo-fisico#firmware-del-prototipo-motor_clasificadorino), [14](14-Modbus-y-vision-por-computador)). Las tablas del final corresponden al diseño OpenPLC y quedan como protocolo para cuando ese programa se cargue en el ESP32.
>
> ✏️ **COMPLETAR:** columna "Resultado obtenido" y evidencias (fotos o fragmentos del video).

## Pruebas del prototipo implementado (firmware + visión)

| # | Prueba | Esperado | Resultado obtenido | Evidencia |
|---|---|---|---|---|
| F1 | ESP32 se conecta al hotspot | Monitor serie: `Conectado. IP: 192.168.43.200` y `Servidor TCP escuchando en puerto 8080` | ✏️ | ✏️ |
| F2 | Comando `E` | Banda arranca con rampa hacia EXPORT | ✏️ | ✏️ |
| F3 | Comando `L` con la banda en EXPORT | Frena hasta 0 y luego arranca hacia LOCAL (sin reversa brusca) | ✏️ | ✏️ |
| F4 | Comando `S` | Banda se detiene con rampa | ✏️ | ✏️ |
| F5 | Cerrar el cliente TCP con la banda en marcha | `Cliente desconectado. Deteniendo por seguridad.` y banda detenida | ✏️ | ✏️ |
| F6 | Apagar el hotspot con la banda en marcha | Banda detenida; reconexión automática | ✏️ | ✏️ |
| V1 | Handshake Modbus de la visión (`tests/plc_client_test.py --selftest`) | 6/6 decisiones en orden, escrituras inválidas rechazadas | **OK** (28-sep-2026, modos `seq` y `coil`) | Salida en [14](14-Modbus-y-vision-por-computador#handshake-ninguna-fruta-se-pierde) |
| V2 | Mandarina limpia y grande bajo la cámara | Overlay verde, EXPORT, una sola decisión por fruta | ✏️ | ✏️ |
| V3 | Mandarina con mancha | Overlay rojo, LOCAL, `spot_ratio` alto en el CSV | ✏️ | ✏️ |
| V4 | Mandarina pequeña | LOCAL `(small)` | ✏️ | ✏️ |
| V5 | Visión arrancada con `--no-laya` | Todas las frutas LOCAL (fail-safe) | ✏️ | ✏️ |
| V6 | Ciclo completo: fruta → decisión → comando al ESP32 → banda al destino correcto | Banda gira hacia el destino de la decisión | ✏️ | ✏️ |
| V7 | Precisión con N mandarinas reales | Aciertos / N (comparar con la clasificación manual) | ✏️ | `decisions.csv` |

## Protocolo para el diseño OpenPLC (pendiente de despliegue)

### Prueba incremental del hardware

| # | Prueba | Esperado | Resultado obtenido |
|---|---|---|---|
| 1 | LED controlado por el LADDER | Verde ON con el sistema activo | ✏️ |
| 2 | Lectura de un sensor IR | `Sensor_Centro` = 1 con la mano delante | ✏️ |
| 3 | START / STOP | Verde ON / OFF | ✏️ |
| 4 | E-STOP y rearme | Rojo ON; soltar → START rearma → START arranca | ✏️ |
| 5 | Un sentido del motor sin carga | Gira hacia exportación con CV = 1 | ✏️ |
| 6 | Otro sentido e interlock | Gira hacia local con CV = 2; nunca IN1 = IN2 = 1 | ✏️ |
| 7 | Sensores de extremo | El motor para al detectar | ✏️ |
| 8 | Contadores | +1 por mandarina; a las 50 → caja +1 | ✏️ |
| 9 | Modbus | Lectura de estado y escritura de CV desde Python | ✏️ |
| 10 | Visión integrada | Ciclo automático completo | ✏️ |

### Validación contra requisitos

| # | Caso | Requisito | Esperado | Resultado obtenido | Evidencia |
|---|---|---|---|---|---|
| 1 | Sin START, mandarina + CV = 1 | RF1 | No hay movimiento | ✏️ | ✏️ |
| 2 | E-STOP durante el movimiento | RF2 | Motor OFF al instante, rojo ON; rearme + START → continúa al mismo destino | ✏️ | ✏️ |
| 3 | STOP durante el movimiento | R2 | Motor OFF; START → continúa | ✏️ | ✏️ |
| 4 | Exportación | R1, R4 | Solo gira hacia exportación; para en IR-E; contador sube | ✏️ | ✏️ |
| 5 | Local | R1, R4 | Solo gira hacia local | ✏️ | ✏️ |
| 6 | Interlock | RF3 | Nunca los dos sentidos | ✏️ | ✏️ |
| 7 | Una fruta = un conteo | RF7 | +1 exacto por llegada | ✏️ | ✏️ |
| 8 | Conteo de cajas | RF8 | A las 50 → `Cajas` +1 y `MandarinasCaja` = 0 | ✏️ | ✏️ |
| 9 | CV = 3 | RF4 | Alarma, sin movimiento; START resetea | ✏️ | ✏️ |
| 10 | Python apagado | RF5 | A los 10 s alarma de timeout, sin movimiento | ✏️ | ✏️ |
| 11 | Mandarina retirada durante el movimiento | RF6 | A los 8 s alarma y motor OFF | ✏️ | ✏️ |
| 12 | Resultado antiguo en el registro | RF9 | No produce movimiento en el ciclo siguiente | ✏️ | ✏️ |
| 13 | Cable de STOP desconectado | Falla segura | El sistema se detiene / no arranca | ✏️ | ✏️ |
