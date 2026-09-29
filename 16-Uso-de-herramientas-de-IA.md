# 16. Uso de herramientas de IA

En el proyecto la IA aparece de dos formas distintas, que se declaran por separado:
1. **IA como parte de la solución:** modelos que clasifican las mandarinas.
2. **IA como herramienta de desarrollo:** asistentes usados para escribir guías, código y documentación.

## 1. IA como parte de la solución

| Modelo | Uso | Cómo se validó |
|---|---|---|
| **YOLOE-26n-seg** (Ultralytics) [13], [14] | Detección, segmentación y tracking (con ByteTrack [15]) de cada mandarina | Benchmark sobre 1001 imágenes de test, COCO y video de banda ([14.1](14-1-Seleccion-del-modelo-de-vision)). Su clasificación GOOD/BAD zero-shot se **descartó** por baja accuracy (0.47–0.55) |
| **Laya Vision** (`thaitea/laya-vision`, SmolVLM-256M) [19], [20] | Pregunta "Is there a black stain or mark on the fruit?" sobre cada fruta; pesa 30 % en la calidad | 219 recortes reales etiquetados a mano: solo con el prompt anterior no separaba limpias de manchadas (0.14 vs 0.12). Con el prompt final y combinado con el detector de manchas: 97 % / 90 % ([14.2](14-2-Sistema-de-vision-en-tiempo-real#por-qué-esta-combinación-medido-con-nuestras-mandarinas)) |
| **Grounding DINO + SAM 2.1** (Grounded SAM 2) [16]–[18] | Solo en el benchmark, como alternativa | Descartado: 1.7 FPS en video y 1 de 15 frutas BAD detectadas en la banda |

Decisiones de seguridad frente a la IA: la decisión de cada fruta es **definitiva** (latched), si Laya falla la fruta va a **LOCAL** (nunca se exporta sin inspección), y el tamaño se mide **sin IA** (geometría de la máscara). Además, la visión **no controla el motor**: publica una decisión que el controlador ejecuta.

## 2. IA como herramienta de desarrollo

| Herramienta | Modelo | Para qué se usó |
|---|---|---|
| **Claude Code** (Anthropic) [25] | Claude Opus 5.5 | Guía paso a paso de CODESYS; guía de OpenPLC (incluida la verificación del mapa Modbus en el código fuente del firmware de OpenPLC Editor 4.2.1); guion del video; redacción de esta wiki a partir de los archivos del proyecto y del repositorio de visión |
| ✏️ **COMPLETAR** | ✏️ | ✏️ Herramienta(s) usadas para escribir el código del repositorio VISION_MANDARINAS (benchmark, aplicación, firmware) |

### Prompts exactos (Claude Code)

Se copian tal como se escribieron, sin corregir ortografía (solo se omiten las rutas locales de los archivos adjuntados: enunciado, rúbrica y guías del proyecto).

**28-sep-2026 — Guía de CODESYS**
```text
quiero que veas este archivo y me des un paso a paso de como desarrollar el codesys, ten en cuenta que como estoy trabajando en mac, lo que me des lo voy a hacer en otro computadow windows. quiero el paso a paso detallado de como hacer el codesys, si no entiendo algo te preguntare. tambien quiero que tengas en cuenta lo que hagamos para despues meter todo ese progreso en una wiki, aunque todavia no te preocupes por la wiki, lo primero es sacar el codesys para que funcione correctamente. en el archivo esta todo el contexto para que me des el paso a paso. ten en cuenta que estoy trabajando con codesys v3.5 sp22 patch 3. comencemos
```

**28-sep-2026 — Guía de OpenPLC**
```text
dentro de la guia hay las suficientes instrucciones para que tu desarrolles el openplc? solo responde a esta pregunta
```
```text
estas seguro que es lo unico que necesitas para desarrollar todo el openplc?
```
```text
aqui tienes la rubrica y el enunciado, tenlo en cuenta pero nunca pierdas lo que al final es nuestra solucion y lo que estamos proponiendo nosotros
```
```text
necesito es que me digas que necesitas para el openplc, ya lo que aparece en la guia es lo que vamos a hacer y presentar, tampoco te preocupes por las fechas,necesito es hacer el openplc
```
```text
hay algunas cosas que puedo contestarte, actualiza acorde a lo que ya tenga respuesta: tenemos openplc.editor_4.2.1,La ESP es la WROOM32, El puente H es el L298N. dame lo que necesitas actualizado para saber que falta entonces
```
```text
mientras encuentro las respuestas de lo que me pides, no pierdas precisamente lo que estamos hablando, quiero preguntar tu capacidad de trabajar tu mismo el openplc, quiero que seas totalmente honesto de lo que puedes hacer, dame un porcentaje si quieres representando que tanto o que capacidad tienes para desarrollar todo el openplc, y dime, si algo, que tendria que hacer yo manualmente.
```
```text
aqui te voy a responder lo que me pediste, pero quiero hacer una aclaracion, sigue porfavor nuestra solucion, aunque haya cosas que tal vez no solucionemos es al final con lo que vamos a presentar, mira los archivos de esta guia. quiero que me des un paso a paso, de todo lo que toca hacer en openplc, el paso a paso muy claro. pasame esto como un .md en formato de prompt.

1. ESP32 WROOOM DevKit 30 pines CP2102
2.  si
3. si y conectado a la ESP32 no tiene el jumper  de 5V
4. el motor se ha alimentado con una pila de 7.4 V 5.92Wh 800mAh
5. lo que dije y el ESP32 está siendo alimentado por usb c
6. FC-51
7. START y STOP dos botones NC, E stop un final de carrera
8. los leds diodos normales
9. a
10. CV_ID
11. HOTSPOT del celular
12. Info aún no disponible
13. info no disponible
14. no deben hacer nada de esto, descartalo. sigue la solucion propuesta por nosotros
15. basado en número de   Mandarinas caídas por cada 50 mandarinas es una caja
```

**28-sep-2026 — Guion del video**
```text
necesito que me generes un guion ya sabiendo lo que hicimos para explicarlo bien. no quiero que generes el archivo, solo dame que decir para 3 personas de max 10 min. te vuelvo a pasar la rubrica.
```
```text
piensa que el video va a ser con ya la maqueta, como tal no tenemos diapositvas, direcciona el guion teniendo en cuenta esto.
```

**28-sep-2026 — Wiki**
```text
ya cree un repositorio en mi github,se llama https://github.com/santiagoguti17/Parcial-2-IIoT-Grupo-2, necesito que crees la wiki con todos los avances que hemos tenido, no quiero que salgas como contribuidor, a toda costa no salgas como quien hizo los commits, que sea mi cuenta santiagoguti17 el que hizo todo.
```
```text
continua haciendo la wiki, ten en cuenta ahora este repo que fue lo que hicimos para lo de computer vision, documentalo bien https://github.com/Limao0521/VISION_MANDARINAS
```

✏️ **COMPLETAR:** prompts usados para el repositorio de visión y cualquier otra herramienta de IA (ChatGPT, Copilot, etc.).

### Cómo se validó lo generado con IA

| Producto | Validación |
|---|---|
| Guía y programa CODESYS | Implementación en CODESYS V3.5 SP22 Patch 3 (Windows), compilación y ejecución de los casos de [11](11-Validacion-por-simulacion) en modo simulación. ✏️ confirmar y anotar resultados |
| Mapa Modbus de OpenPLC | Contrastado con el código fuente del firmware que genera OpenPLC Editor 4.2.1 para el ESP32 |
| Código de visión | Métricas del benchmark ([14.1](14-1-Seleccion-del-modelo-de-vision)), recortes etiquetados a mano ([14.2](14-2-Sistema-de-vision-en-tiempo-real)), pruebas automáticas del repositorio; el autotest Modbus se ejecutó el 28-sep-2026 con resultado OK |
| Firmware ESP32 | Pruebas en la maqueta ([15](15-Validacion-fisica)). ✏️ resultados |
| Wiki | Revisada por el equipo contra lo realmente implementado. Donde lo implementado difiere del diseño (OpenPLC no desplegado), se declara explícitamente |

**Criterio del equipo:** la IA propone y el equipo decide. La arquitectura (visión + banda bidireccional + PLC) es propia del equipo, y todo resultado reportado en esta wiki se midió o se probó.
