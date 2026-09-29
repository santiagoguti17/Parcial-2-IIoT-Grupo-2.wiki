# 13.1 Selección del modelo de visión (benchmark zero-shot)

*Los números entre corchetes remiten a las [Referencias](19-Referencias).*

Antes de construir la aplicación en tiempo real se compararon **dos arquitecturas de visión de vocabulario abierto** que no necesitan entrenamiento (*zero-shot*). La pregunta era cuál sirve para clasificar mandarinas GOOD (exportación) / BAD (consumo local) **sobre una banda en tiempo real**.

Código: `prepare_data.py`, `benchmark.py` y `src/` del [repositorio](https://github.com/Limao0521/VISION_MANDARINAS). Resultados completos: `results/summary.md`.

## Arquitecturas comparadas

| Arquitectura | Cómo clasifica |
|---|---|
| **YOLOE-26n-seg** (Ultralytics) [13], [14] | Un solo modelo: detecta, segmenta y clasifica con un *prompt* de texto (**yoloe_tp**) o con imágenes de ejemplo (*visual prompt*, **yoloe_vp**). Tracking con ByteTrack [15]. |
| **Grounded SAM 2** = Grounding DINO-T + SAM 2.1 Tiny/Small [16]–[18] | Grounding DINO encuentra la caja y la frase del prompt (la clase). SAM 2.1 genera la máscara desde la caja y la propaga en video. Variantes **gsam2_t** (SAM 2.1 Tiny) y **gsam2_s** (Small). |

## Datos y protocolo

| Uso | Dataset | Mapeo |
|---|---|---|
| Clasificación | **FruitNet** [21], naranjas *Good* / *Bad* | Good → GOOD, Bad → BAD |
| Clasificación | **Citrus Fruits** [22], solo frutos | healthy → GOOD; black spot, canker, greening, scab → BAD |
| Segmentación | **COCO 2017** [23], categoría *orange* | Prompt de solo fruta `"orange"` |
| Tracking y tamaño | Video sintético de banda: recortes reales pegados sobre una banda en movimiento (1280×720, 30 fps), con diámetros conocidos | Ground truth exacto de ID, clase, máscara y diámetro |

- Los prompts y umbrales se eligieron en un split **dev** (≈170 imágenes). Todo lo reportado es sobre el split **test** (1001 imágenes), que no se usó para elegir nada.
- **Restricción de seguridad:** solo se aceptan umbrales que detectan fruta en **≥ 95 %** de las imágenes. Una fruta no detectada pasaría sin inspección. Sin esta regla, YOLOE "ganaba" con 70 % de accuracy usando un umbral que no veía fruta en el 34 % de las imágenes.
- Hardware: NVIDIA RTX 3070 Laptop (8 GB), Windows, torch 2.11 + CUDA 12.8.

## Prompts probados (idénticos para las dos arquitecturas)

| Set | Frases |
|---|---|
| P1 | fresh orange / rotten orange |
| P2 | healthy orange / diseased orange with dark spots |
| P3 | clean smooth orange / blemished orange / moldy orange |
| P4 | orange / dark spot / mold / rotten patch (BAD si un defecto cae dentro de la fruta) |
| P5 | fresh mandarin / rotten mandarin / mandarin with spots |
| P6 | orange / rotten fruit / dark spot / mold / rotten patch |
| VP_k2 | *Visual prompt*: 2 ejemplos GOOD + 2 BAD recortados del split dev |

![Ejemplos del visual prompt](images/cv_visual_prompt_k2.jpg)

Mejor configuración por arquitectura (en dev): YOLOE texto → P1, umbral 0.05 · YOLOE visual → VP_k2, umbral 0.05 · Grounded SAM 2 → **P4**, umbral 0.25.

## Resultados (split test, 1001 imágenes)

| Config | Acc | Precisión BAD | Recall BAD | F1 BAD | ms/img (p95) | FPS | VRAM pico |
|---|---|---|---|---|---|---|---|
| yoloe_tp (P1) | 0.465 | 0.500 | 0.563 | 0.530 | 30.0 (34.5) | **33.3** | 117 MB |
| yoloe_vp (VP_k2) | 0.546 | 0.542 | 0.979 | 0.698 | 29.9 (34.6) | **33.4** | 94 MB |
| gsam2_t (P4) | **0.842** | 0.840 | 0.871 | **0.855** | 288.9 (339.0) | 3.5 | 1879 MB |
| gsam2_s (P4) | **0.842** | 0.840 | 0.871 | **0.855** | 300.5 (349.0) | 3.3 | 1892 MB |

![Matrices de confusión](images/cv_matrices_confusion.png)

*Matrices de confusión en test. YOLOE con visual prompt marca como BAD 443 de las 465 frutas GOOD.*

<details><summary>Ejemplos: YOLOE con prompt de texto (izquierda) vs. visual prompt (derecha)</summary>

![YOLOE texto vs visual](images/cv_yoloe_text_vs_visual.jpg)

En zero-shot las dos variantes marcan como BAD frutas sanas; la máscara y el diámetro, en cambio, son consistentes.
</details>

Tiempo de Grounded SAM 2: Grounding DINO 241 ms + SAM 2 48 ms. El cuello de botella es Grounding DINO (83 %), por eso cambiar SAM 2 Tiny por Small no mejora la accuracy (la clase la da Grounding DINO) y suma 12 ms.

### Segmentación (COCO *orange*) y tamaño

| Config | F1 @ IoU 0.5 | mIoU emparejadas | Error de diámetro |
|---|---|---|---|
| yoloe_tp | 0.418 | 0.844 | 4.35 % |
| gsam2_t | **0.594** | **0.893** | **3.26 %** |

### Tracking en el video de banda (1280×720)

| Config | FPS | MOTA | Cambios de ID | mIoU de máscara | Frutas BAD detectadas | Error de tamaño |
|---|---|---|---|---|---|---|
| yoloe_tp | **24.7** | 0.455 | 4 | 0.952 | **9 / 15** | 1.56 % |
| gsam2_t | 1.7 | 0.783 | 7 | 0.975 | 1 / 15 | 0.49 % |

| YOLOE-26n-seg (~29 FPS) | Grounded SAM 2 |
|---|---|
| ![Tracking YOLOE](images/cv_tracking_yoloe.jpg) | ![Tracking Grounded SAM 2](images/cv_tracking_gsam2.jpg) |

## Decisión y justificación

**Se eligió YOLOE-26n-seg para la banda en tiempo real.** Los números muestran que su clasificación GOOD/BAD en zero-shot no sirve, así que en la aplicación final **YOLOE solo detecta, segmenta y rastrea la fruta**. La calidad superficial se evalúa aparte (detector de manchas + Laya Vision, ver [14.2](14-2-Sistema-de-vision-en-tiempo-real)).

1. **Tiempo real.** Grounded SAM 2 va 10–14 veces más lento (1.7 FPS en video). Una fruta que cruza el campo de visión en ~1 s aparecería en 1–2 frames, y así no hay tracking fiable. YOLOE da 25–33 FPS con máscara y tracking.
2. **Lo que YOLOE hace bien no depende del texto:** detectar la fruta, segmentarla (IoU 0.95 en el video) y medir su tamaño (error 1.6 %). Eso es justo lo que se reutiliza.
3. **Ninguno sirve tal cual para la clase.** Grounded SAM 2 acierta 0.84 en fotos, pero en el video de banda detectó solo **1 de 15** frutas BAD: no reconoce como "orange" una fruta muy podrida, y las manchas pequeñas no activan los prompts de defecto.
4. **Recursos:** YOLOE usa ≈ 0.1–0.3 GB de VRAM frente a 1.9–2.8 GB, y se integra con un solo modelo (`model.track()`).

Descartado: una regla de manchas por color aplicada a FruitNet no superó 0.47 de accuracy, porque la piel verde o moteada de las naranjas *Good* del dataset dispara el criterio. Por eso, en la aplicación final, el detector de manchas se rediseñó con contraste local y se ajustó con fotos de nuestras propias mandarinas ([13.2](13-2-Sistema-de-vision-en-tiempo-real#calidad-superficial-manchas--laya-vision)).

## Medición de tamaño desde la máscara (`src/size.py`)

| Medida | Fórmula | Uso |
|---|---|---|
| `eq_diameter_px` | 2·√(A/π), A = píxeles de la máscara | **Medida principal**: usa todos los píxeles y es estable frente a bordes ruidosos |
| `feret_max_px` / `feret_min_px` | Ancho máximo/mínimo del casco convexo en 180 direcciones (como un pie de rey) | El calibre comercial de cítricos es el diámetro ecuatorial máximo |
| `ovality`, `circularity`, `solidity` | `cv2.fitEllipse`, 4πA/P², A/A_casco | Máscara rota, frutas pegadas, fruta deformada |
| `truncated` | La máscara toca el borde | **No se mide** una fruta cortada por el borde |

## Limitaciones del benchmark

- El video de banda es **sintético** (recortes reales pegados sobre una banda simulada).
- FruitNet son fotos de 256 px tomadas a mano, no sobre una banda.
- El split dev es pequeño (≈170 imágenes).
- En Windows cada lanzamiento de kernel cuesta ~23 µs, lo que infla la latencia de los dos modelos (la proporción entre ellos se mantiene).
- COCO pudo estar en el preentrenamiento de alguno de los modelos.

## Cómo reproducir

```powershell
py -3.10 -m venv .venv ; .venv\Scripts\activate
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu128
pip install -r requirements_benchmark.txt
python prepare_data.py                              # ~3.5 GB de descarga la primera vez
python benchmark.py                                 # dev -> test -> seg -> video -> report
python benchmark.py --limit 40 --stages dev test    # prueba rápida
```
