# 16. Uso de herramientas de IA

En el proyecto la IA aparece de dos formas distintas, que se declaran por separado:
1. **IA como parte de la solución:** modelos que clasifican las mandarinas.
2. **IA como herramienta de desarrollo:** asistentes usados para escribir guías, código y documentación.

## 1. IA como parte de la solución

| Modelo | Uso | Cómo se validó |
|---|---|---|
| **YOLOE-26n-seg** (Ultralytics) [13], [14] | Detección, segmentación y tracking (con ByteTrack [15]) de cada mandarina | Benchmark sobre 1001 imágenes de test, COCO y video de banda ([13.1](13-1-Seleccion-del-modelo-de-vision)). Su clasificación GOOD/BAD zero-shot se **descartó** por baja accuracy (0.47–0.55) |
| **Laya Vision** (`thaitea/laya-vision`, SmolVLM-256M) [19], [20] | Pregunta "Is there a black stain or mark on the fruit?" sobre cada fruta; pesa 30 % en la calidad | 219 recortes reales etiquetados a mano: solo con el prompt anterior no separaba limpias de manchadas (0.14 vs 0.12). Con el prompt final y combinado con el detector de manchas: 97 % / 90 % ([13.2](13-2-Sistema-de-vision-en-tiempo-real#por-qué-esta-combinación-medido-con-nuestras-mandarinas)) |
| **Grounding DINO + SAM 2.1** (Grounded SAM 2) [16]–[18] | Solo en el benchmark, como alternativa | Descartado: 1.7 FPS en video y 1 de 15 frutas BAD detectadas en la banda |

Decisiones de seguridad frente a la IA: la decisión de cada fruta es **definitiva** (latched), si Laya falla la fruta va a **LOCAL** (nunca se exporta sin inspección), y el tamaño se mide **sin IA** (geometría de la máscara). Además, la visión **no controla el motor**: publica una decisión que el controlador ejecuta.

## 2. IA como herramienta de desarrollo

| Herramienta | Modelo | Para qué se usó |
|---|---|---|
| **Claude Code** (Anthropic) [25] | Claude Opus 5.5 | Guía paso a paso de CODESYS; guía de OpenPLC (incluida la verificación del mapa Modbus en el código fuente del firmware de OpenPLC Editor 4.2.1); guion del video; Creación del modelo de Computer Vision para la clasificación de mandarinas |

### Prompts exactos (Claude Code)

Se copian tal como se escribieron, sin corregir ortografía (solo se omiten las rutas locales de los archivos adjuntados: enunciado, rúbrica y guías del proyecto).

**28-sep-2026 — Guion del video**
```text
necesito que me generes un guion ya sabiendo lo que hicimos para explicarlo bien. no quiero que generes el archivo, solo dame que decir para 3 personas de max 10 min. te vuelvo a pasar la rubrica.
```
```text
piensa que el video va a ser con ya la maqueta, como tal no tenemos diapositvas, direcciona el guion teniendo en cuenta esto.
```

### Cómo se validó lo generado con IA

| Producto | Validación |
|---|---|
| Guía y programa CODESYS | Implementación en CODESYS V3.5 SP22 Patch 3 (Windows), compilación y ejecución de los casos en modo simulación.|
| Mapa Modbus de OpenPLC | Contrastado con el código fuente del firmware que genera OpenPLC Editor 4.2.1 para el ESP32 |
| Código de visión | Métricas del benchmark ([13.1](13-1-Seleccion-del-modelo-de-vision)), recortes etiquetados a mano ([13.2](13-2-Sistema-de-vision-en-tiempo-real)), pruebas automáticas del repositorio; el autotest Modbus se ejecutó el 28-sep-2026 con resultado OK |

**Criterio del equipo:** la IA propone y el equipo decide. La arquitectura (visión + banda bidireccional + PLC) es propia del equipo, y todo resultado reportado en esta wiki se midió o se probó.
