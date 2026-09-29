# 16. Resultados y limitaciones

## Resultados

| Componente | Resultado | Evidencia |
|---|---|---|
| LADDER + HMI en CODESYS | Lógica completa controlada por tiempo: marcha/paro, E-STOP, interlock, alarmas, conteo de mandarinas y cajas, HMI animado | [9](09-LADDER-CODESYS), [10](10-HMI-CODESYS), [11](11-Validacion-por-simulacion) ✏️ resultados |
| Selección del modelo de visión | Benchmark medido de 4 configuraciones sobre 1001 imágenes de test, segmentación COCO y video de banda: YOLOE-26n-seg elegido por tiempo real (25–33 FPS) y calidad de máscara (IoU 0.95, error de tamaño 1.6 %) | [14.1](14-1-Seleccion-del-modelo-de-vision) |
| Visión en tiempo real | Cámara del celular → PC con GPU: detección, tracking, tamaño y calidad por fruta, decisión única EXPORT/LOCAL; ≈ 17 FPS en el navegador y 60–120 ms de Laya por fruta | [14.2](14-2-Sistema-de-vision-en-tiempo-real) |
| Calidad superficial | Con 219 recortes de nuestras mandarinas: **97 %** de las limpias aceptadas y **90 %** de las manchadas rechazadas | [14.2](14-2-Sistema-de-vision-en-tiempo-real#por-qué-esta-combinación-medido-con-nuestras-mandarinas) |
| Comunicación industrial | Servidor Modbus TCP propio con handshake latched + ACK + heartbeat; autotest 6/6 decisiones sin pérdidas | [14](14-Modbus-y-vision-por-computador) |
| Prototipo físico | Banda bidireccional real con ESP32 + L298N: rampa de velocidad, inversión segura y parada por pérdida de comunicación | [13](13-Prototipo-fisico), [15](15-Validacion-fisica) ✏️ resultados |
| Precisión en la demo con fruta real | ✏️ **COMPLETAR:** N frutas, aciertos, errores | ✏️ `decisions.csv` |

## Limitaciones

### Prototipo físico
- **OpenPLC no se desplegó.** El LADDER controlado por sensores ([12](12-LADDER-OpenPLC)) está diseñado, pero la maqueta usa un firmware Arduino. El requisito R4 del enunciado se cumple solo en parte ([3](03-Requisitos)).
- El firmware **no usa sensores**: la banda gira en el sentido de la última clase hasta recibir `S` u otra clase. No confirma la llegada al extremo.
- Sin **START, STOP ni E-STOP físicos**, ni pilotos verde y rojo, en la maqueta. La parada de seguridad es por desconexión del PC o pérdida del Wi-Fi.
- El conteo de mandarinas y cajas del prototipo lo lleva la visión, no un PLC.
- ✏️ Cómo se envían los comandos `E`/`L` del PC al ESP32 (no está en el repositorio).

### Visión por computador
- La calidad se ajustó con **4 mandarinas y manchas dibujadas** (219 recortes), sin un conjunto de prueba independiente. Con defectos naturales el desempeño puede cambiar.
- En zero-shot, la clasificación GOOD/BAD de YOLOE no es fiable (accuracy 0.47–0.55), por eso solo se usa para detectar y segmentar.
- El benchmark de tracking usa un video **sintético**.
- Se necesita un PC con **GPU NVIDIA** para el tiempo real. Laya Vision tiene licencia **CC BY-NC-SA 4.0** (no comercial), lo que impide usarla tal cual en la planta de Fruver 1A.
- El tamaño depende de la calibración de la cámara. Si cambian la altura o el celular, hay que recalibrar.
- La latencia depende del Wi-Fi (el celular envía el video al PC).

### Simulación CODESYS
- Si el motor se detiene a mitad del recorrido, el temporizador de viaje se reinicia ([11](11-Validacion-por-simulacion)).
- La banda de cajas vacías del proceso original queda fuera del alcance.

## Trabajo futuro

1. Cargar el LADDER de OpenPLC en el ESP32 con los sensores IR, pulsadores y pilotos del [diagrama eléctrico](07-Diagrama-electrico).
2. Conectar la visión con OpenPLC mediante una clase `OpenPlcClient` que escriba `CV_Result` + `CV_ID` ([14](14-Modbus-y-vision-por-computador#interfaz-diseñada-visión--esp32-con-openplc-no-desplegada)).
3. Grabar la banda real, auto-etiquetar con Grounded SAM 2 y hacer *fine-tuning* de YOLOE con las clases `good` / `bad` (plan del benchmark).
4. Medir la precisión con un conjunto de prueba de fruta con defectos naturales, separado del de ajuste.
5. Sustituir Laya Vision por un modelo con licencia comercial, o entrenar un clasificador propio.
