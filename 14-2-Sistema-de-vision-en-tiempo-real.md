# 14.2 Sistema de visión en tiempo real

Aplicación final del [repositorio VISION_MANDARINAS](https://github.com/Limao0521/VISION_MANDARINAS) (`app.py`). Toma el video de una cámara, clasifica cada mandarina como **EXPORT** o **LOCAL** y publica la decisión para el PLC.

> ✏️ **COMPLETAR:** capturas de la aplicación funcionando con las mandarinas reales:
> `![Panel web](images/cv_app_panel.png)` · `![Overlay EXPORT](images/cv_app_export.png)` · `![Overlay LOCAL](images/cv_app_local.png)`

## Arquitectura

```text
CÁMARA (navegador del celular / PC, o webcam local) ─ recorte ROI
  └─ JPEG por WebSocket seguro (wss, 2 frames en vuelo) ─► YOLOE-26n-seg (detección + máscara + ByteTrack)
       ◄─ JSON (polígonos + etiquetas) que el navegador dibuja sobre su video en vivo
            └─ estado por track_id (3 mejores recortes por área × confianza × nitidez, diámetro)
                 └─ recorte bueno ─► calidad (hilo aparte): detector de manchas + Laya Vision → P_GOOD
                 └─ tamaño: máscara → diámetro px → mm
                      └─ decisión determinista LATCHED: EXPORT / LOCAL
                           ├─ servidor Modbus TCP (handshake con ACK)
                           ├─ CSV + recortes clasificados
                           └─ overlay + panel web
```

### Módulos

| Archivo | Función |
|---|---|
| `app.py` | Servidor FastAPI: HTTPS, WebSocket, API de ajustes y calibración; arranca Modbus |
| `config.yaml` | Todos los parámetros ajustables sin tocar código |
| `vision/yolo_detector.py` | YOLOE-26n-seg con `track(persist=True)` en un stream CUDA de alta prioridad |
| `vision/tracker_state.py` | Estado por `track_id`: mejores recortes, diámetros, cuándo decidir |
| `vision/size_estimator.py` | Área, diámetro equivalente, px → mm con corrección de paralaje, calibración |
| `vision/spot_detector.py` | Detector determinista de manchas oscuras y medida de nitidez |
| `vision/laya_classifier.py` | Calidad: Laya Vision + manchas, en un hilo propio |
| `vision/decision_engine.py` | Regla EXPORT/LOCAL y *latch* por fruta |
| `vision/pipeline.py` | Orquestación, registro CSV y recortes, datos del panel |
| `vision/overlay.py` | Dibujo de máscaras y etiquetas |
| `camera/stream_manager.py` | WebSocket, fuente única, reenvío a varios clientes, webcam o video local |
| `camera/tls_cert.py` | Certificado HTTPS autofirmado para las IP de la LAN |
| `integrations/codesys_modbus.py` | Servidor Modbus TCP + handshake + modo simulación |
| `web/` | Interfaz (HTML/JS/CSS) |
| `trackers/bytetrack_mandarinas.yaml` | ByteTrack ajustado |
| `motor_clasificador.ino` | Firmware del ESP32 de la maqueta (ver [13](13-Prototipo-fisico#firmware-del-prototipo-motor_clasificadorino)) |

## 1. Detección, segmentación y tracking

- **Modelo:** `yoloe-26n-seg.pt`, con prompts de texto `mandarin`, `tangerine`, `orange citrus fruit`. Se usan solo para **encontrar** la fruta, no para juzgar su calidad (ver [14.1](14-1-Seleccion-del-modelo-de-vision)).
- Parámetros: `conf = 0.1` (YOLOE zero-shot da confianzas bajas), `iou = 0.5`, `imgsz = 640`, FP16, `retina_masks = true` (máscara a resolución original, para medir mejor).
- **ByteTrack ajustado** para frutas que cruzan el campo en 1–3 s:

| Parámetro | Valor | Motivo |
|---|---|---|
| `track_high_thresh` | 0.20 | Primera asociación con confianzas bajas |
| `track_low_thresh` | 0.05 | Recupera la fruta en frames malos |
| `new_track_thresh` | 0.25 | Menos IDs falsos |
| `track_buffer` | 45 frames | Tolera oclusiones cortas |

## 2. Selección de recortes y disparo de la decisión

Por cada `track_id` se guardan los **3 mejores recortes** con la puntuación:

```text
score = área × confianza × min(1, nitidez / 25)        (× 0.1 si la fruta toca el borde)
```

La nitidez es la varianza del laplaciano a 160 px: un recorte movido o desenfocado se penaliza.

| Disparo | Condición |
|---|---|
| `best_crop` | Recorte completo (no toca el borde) con `área ≥ 1200 px`, `conf ≥ 0.15` y `≥ 5 frames` observados |
| `zone` | Igual, pero además el centro de la fruta está dentro de la `DECISION_ZONE` (desactivada por defecto) |
| `lost` | La fruta desaparece 20 frames sin decisión → se decide con sus mejores recortes |

## 3. Tamaño

- Diámetro equivalente: `D_px = 2·√(área/π)`, **mediana** de todos los frames en que la fruta está completa.
- Conversión a mm sin calibrar: el lado mayor de la imagen cubre `2·H·tan(FOV/2)` sobre la banda (H = 475 mm, FOV = 67° → ≈ 630 mm).
- **Corrección de paralaje** (modelo *pinhole*): el ecuador de la fruta está D/2 más cerca de la cámara y se ve más grande. `D = a / (1 + a/(2H))`, con `a = D_px · mm/px`. Sin la corrección, el error a 475 mm es ≈ +6 %.
- El navegador recorta el ROI y reescala, y le informa al backend cuánto. Así la conversión a mm es correcta con cualquier ROI o resolución.
- **Calibración** con una fruta de diámetro conocido: en la web, *Ajustes y calibración* → escribir los mm medidos con pie de rey → **Calibrar**. Queda guardado en `geometry.view_long_side_mm`. Valor actual en `config.yaml`: **400.7 mm**.

| Modo | Umbral "grande" | Configuración actual |
|---|---|---|
| `px` | `D_px ≥ size_threshold_px` | **Activo:** 120 px |
| `mm` | `D_mm ≥ size_threshold_mm` | 80 mm (la norma UNECE FFV-14 [8] exige un mínimo de 45 mm para mandarinas; el calibre comercial lo fija el cliente) |

✏️ **COMPLETAR:** umbral de tamaño usado en la demo y por qué (p. ej. medido con las mandarinas de prueba).

## 4. Calidad superficial: manchas + Laya Vision

### Detector de manchas (`vision/spot_detector.py`, sin IA)

1. Reescala la fruta a un diámetro fijo de 160 px, para que el resultado no dependa de la distancia a la cámara.
2. Erosiona la máscara (15 %) para descartar el borde y la sombra de contacto.
3. Convierte a CIE L\*a\*b\*. Un píxel es **mancha** si:
   - es **más oscuro que su entorno** en la fruta: `L* < L*_local − 12`. Así se ignora el sombreado natural de una esfera.
   - **y pierde el color de la piel**: `croma < 0.75 · croma mediana`. Una sombra sigue siendo naranja; la tinta, el moho o la podredumbre no.
4. Un cierre morfológico (9 px) une trazos finos y moteado.
5. `spot_ratio` = área manchada / área de la fruta, **mediana** sobre los 3 mejores recortes.

### Laya Vision

[Laya Vision](https://github.com/r33drichards/laya-vision) [20] (`thaitea/laya-vision`, 201 M parámetros, backbone SmolVLM-256M [19]) es un modelo de visión-lenguaje que responde preguntas sobre una imagen con probabilidades. Se le pregunta, sobre el mejor recorte:

```text
modo noul: "Is there a black stain or mark on the fruit?"   →   P_GOOD_laya = 1 − P(sí)
```

Corre en un **hilo aparte** y en un stream CUDA de baja prioridad, así YOLO nunca espera. Con preprocesado en GPU y bf16 tarda **60–120 ms** por fruta (antes 200–590 ms).

### Combinación

```text
P_GOOD_manchas = 1 − spot_ratio / (2 · 0.09)            (spot_ratio = 0.09 → 0.5)
P_GOOD         = 0.3 · P_GOOD_laya + 0.7 · P_GOOD_manchas
surface_good   = P_GOOD ≥ 0.5 (QUALITY_THRESHOLD)
```

### Por qué esta combinación (medido con nuestras mandarinas)

Se etiquetaron a mano **219 recortes reales de 4 mandarinas** del equipo (196 nítidos; 41 con una mancha dibujada para simular el defecto):

| Método | Limpias aceptadas | Manchadas rechazadas |
|---|---|---|
| Laya, prompt anterior (opciones "fresh / rotten / damaged / dark spots") | No separa: P(GOOD) = 0.14 en limpias y 0.12 en manchadas | — |
| Laya sola, prompt nuevo ("black stain or mark") | 90 % | 71 % |
| Detector de manchas solo | 95 % | 93 % |
| **0.3 · Laya + 0.7 · manchas (configuración final)** | **97 %** | **90 %** |

> **Limitación:** los parámetros se ajustaron con esos mismos recortes (no hay un conjunto de prueba separado), con solo 4 frutas y manchas dibujadas. Con fruta con defectos naturales (podredumbre, moho, golpes) hay que revisar `spot_ratio` y `p_laya` en el CSV y reajustar `quality.spot_threshold` y `quality.laya_weight`.

## 5. Decisión

| Paso | Regla |
|---|---|
| Decisión | `EXPORT = surface_good AND large`; `LOCAL = NOT EXPORT` |
| Latch | La primera decisión de un `track_id` es **definitiva**; no cambia aunque la fruta siga en la imagen |
| Fail-safe | Si Laya falla o no está disponible → **LOCAL** (`fail_safe_local: true`). Nunca se exporta una fruta sin inspeccionar |

## 6. Interfaz web

La cámara puede ser la de un celular: el navegador captura con `getUserMedia()` y envía JPEG por WebSocket. Esta API solo funciona en un contexto seguro, por eso el backend sirve **HTTPS** (puerto 8443) con un certificado autofirmado que genera para las IP de la LAN.

- **Sobre el video:** máscara, Track ID, GOOD/BAD, P_GOOD, diámetro y EXPORT/LOCAL. **Verde** = EXPORT, **rojo** = LOCAL, **amarillo** = analizando.
- **ROI (✂):** se arrastra un rectángulo para procesar solo la banda. Reduce la latencia y descarta el fondo.
- **Panel:** FPS, latencias (ida y vuelta, YOLO, Laya, servidor), VRAM, contadores, última decisión, señales Modbus en vivo y decisiones recientes.
- **Ajustes en caliente:** tamaño mínimo, `QUALITY_THRESHOLD`, peso de Laya, umbral de manchas, altura y FOV de la cámara, confianza de YOLO, `DECISION_ZONE` y calibración. Se pueden guardar en `config.yaml` sin perder los comentarios.
- Varios dispositivos pueden mirar a la vez (p. ej. el celular filma y la PC muestra el panel), pero solo uno es la fuente activa.
- Para no acumular latencia, si llegan frames mientras el servidor procesa, solo se conserva **el más nuevo**.

### Rendimiento medido (RTX 3070 Laptop, navegador enviando 800 px)

| | Antes | Ahora |
|---|---|---|
| Laya por fruta | 200–590 ms (CPU, fp32) | **60–120 ms** (GPU, bf16) |
| YOLO mientras Laya clasifica | Mediana 47 ms, picos de 350 ms | ≈ 40 ms (stream CUDA prioritario) |
| Envío | 1 frame en vuelo + JPEG de vuelta | 2 en vuelo, respuesta JSON de pocos KB |
| FPS en el navegador | 3–5 (por Wi-Fi) | **17** con cámara falsa en la misma PC (servidor ≈ 44 ms/frame) |

## 7. Registro de decisiones

- `data/logs/decisions.csv`, una fila por fruta: `timestamp, track_id, yolo_conf, p_good, p_bad, diameter_px, diameter_mm, surface_good, large, decision, yolo_latency_ms, laya_latency_ms, p_laya, spot_ratio, mm_per_px, sharpness, width_px, height_px, area_px, frames_seen, trigger, note`.
- `data/crops/export/` y `data/crops/local/`: el recorte de cada fruta clasificada, p. ej. `20260928_101500_id7_pg0.91_sp0.012_120px.jpg`. Sirven como evidencia y como dataset futuro.

✏️ **COMPLETAR:** tabla o extracto del `decisions.csv` de la demo y algunos recortes de `data/crops/`.

## 8. Configuración en CODESYS (V3.5)

Para conectar CODESYS a la visión como **Modbus TCP Master**:

1. Dispositivo del PLC → **Add Device** → *Ethernet Adapter* (interfaz de red del PC).
2. Debajo: **Modbus TCP Master** y, debajo de este, **Modbus TCP Slave Device**: IP del PC de visión, puerto 502, Unit ID 1, *Response timeout* 1000 ms.
3. Pestaña **Modbus Slave Channel**:

| Canal | Función | Offset | Longitud | Ciclo |
|---|---|---|---|---|
| Status | Read Coils (FC1) | 0 | 5 | 50 ms |
| Data | Read Holding Registers (FC3) | 0 | 13 | 50 ms |
| Ack | Write Single Register (FC6) | 8 | 1 | 50 ms |

4. En *I/O Mapping*, asociar las variables y poner *Always update variables* = Enabled 1.
5. Lógica de ejemplo (ST):

```iecst
// Nueva decisión = VALID y secuencia distinta de la última procesada
IF xDecisionValid AND awData[5] <> wLastSeq THEN
    wLastSeq := awData[5];
    CASE WORD_TO_INT(awData[1]) OF
        1: xEjectLocal := FALSE;   // EXPORT
        2: xEjectLocal := TRUE;    // LOCAL
    END_CASE
    wAckSeq := awData[5];          // ACK -> la visión libera la siguiente decisión
END_IF

// Watchdog: si HEARTBEAT no cambia en 2 s -> fallo de visión
tonWatchdog(IN := (awData[6] = wLastHb), PT := T#2S);
IF awData[6] <> wLastHb THEN wLastHb := awData[6]; END_IF
xVisionFault := tonWatchdog.Q OR NOT xSystemReady;
```

El retardo entre la cámara y el actuador (distancia / velocidad de la banda) lo gestiona el PLC. La visión solo entrega la decisión y su secuencia.

## 9. Instalación y ejecución

```powershell
py -3.10 -m venv .venv ; .venv\Scripts\activate
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu128
pip install -r requirements.txt
git clone https://github.com/r33drichards/laya-vision third_party/laya-vision
pip install -e third_party/laya-vision

python app.py                                  # HTTPS :8443 + Modbus :502 (simulación de PLC según config.yaml)
python app.py --source 0                       # webcam de la PC
python app.py --source data/video/conveyor.mp4 # video en bucle (demo sin cámara)
$env:PLC_SIMULATION="false"; python app.py     # con PLC real
python app.py --no-laya                        # sin Laya (todas LOCAL por fail-safe)
```

Firewall de Windows (una vez, PowerShell como administrador):

```powershell
New-NetFirewallRule -DisplayName "Mandarinas HTTPS" -Direction Inbound -Protocol TCP -LocalPort 8443 -Action Allow
New-NetFirewallRule -DisplayName "Mandarinas Modbus" -Direction Inbound -Protocol TCP -LocalPort 502 -Action Allow
```

Desde el celular (en la misma red): abrir `https://IP_DEL_PC:8443`, aceptar el certificado, elegir la cámara trasera, **▶ Start** y marcar el ROI sobre la banda.

## 10. Pruebas incluidas

| Comando | Qué valida |
|---|---|
| `python tests/plc_client_test.py --selftest` | Handshake Modbus: 6 decisiones en ráfaga, ninguna perdida (**ejecutado: OK**, ver [14](14-Modbus-y-vision-por-computador#handshake-ninguna-fruta-se-pierde)) |
| `python tests/plc_client_test.py --host 127.0.0.1 --port 502` | Cliente tipo CODESYS contra `app.py` en marcha |
| `python tests/run_offline.py --laya-stub` | Pipeline completo sobre el video de banda con Laya simulado |
| `python tests/run_offline.py` | Igual, con Laya real |
| `python tests/ws_client_test.py` | Emula al navegador por `wss` |
| `python tests/browser_check.py --fake-camera` | Edge headless con cámara falsa: overlay sin errores de JavaScript |

## 11. Ajuste rápido

| Síntoma | Ajuste |
|---|---|
| Frutas buenas van a LOCAL por calidad | Subir `spot_threshold` o bajar `QUALITY_THRESHOLD` |
| Frutas buenas van a LOCAL por tamaño | Calibrar y ajustar el umbral de tamaño |
| La mancha no se detecta | Bajar `spot_threshold` (p. ej. 0.06) o subir `laya_weight` |
| No detecta la fruta | Bajar `yolo.conf` (0.05–0.10) o cambiar los prompts |
| Recortes movidos | Más luz (obturador más rápido) |
| Muchos IDs para la misma fruta | Subir `track_buffer` |
| Latencia por Wi-Fi | ROI solo sobre la banda y `camera.send_width` = 640 |
