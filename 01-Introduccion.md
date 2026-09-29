# 1. Introducción

Fruver 1A S.A. cosecha mandarinas para el mercado nacional y, para 2026, se propuso competir en el mercado internacional. Su meta es producir **100 cajas diarias con calidad de exportación**. Hoy la línea de empaque depende de operarios que, a simple vista, separan las mandarinas de exportación (grandes, sin manchas) de las de consumo local y las empacan en cajas de **50 unidades**.

Este proyecto propone y valida una automatización de esa línea basada en conceptos de **Internet Industrial de las Cosas (IIoT)**:

- Un **PLC** ejecuta la lógica de control en lenguaje **LADDER** (IEC 61131-3).
- Un sistema de **visión por computador** en un PC clasifica cada mandarina.
- El PC y el PLC se comunican por **Modbus TCP sobre Wi-Fi**.
- Una **banda transportadora bidireccional** lleva cada mandarina hacia la caja de exportación o hacia la de consumo local.
- Sensores infrarrojos confirman la presencia y la llegada de cada fruta, y el PLC cuenta mandarinas y cajas.

## Objetivos

**General:** diseñar, implementar y validar la automatización del proceso de clasificación y conteo de mandarinas, a nivel de simulación y de prototipo funcional.

**Específicos:**
1. Diseñar la lógica de control en LADDER y validarla en **CODESYS** con una aproximación **controlada por tiempo**, incluyendo un **HMI** animado.
2. Implementar la misma lógica en **OpenPLC** sobre un **ESP32** con una aproximación **controlada por sensores**, usando sensores y actuadores reales.
3. Integrar la clasificación por visión por computador mediante **Modbus TCP**, sin que la visión controle directamente los actuadores.
4. Incorporar funciones de seguridad (parada de emergencia, interlock del puente H, alarmas por tiempo excedido) y pilotos de funcionamiento y anomalía.
5. Contar mandarinas por destino y cajas completas (50 mandarinas = 1 caja).

## Alcance

- Una mandarina por ciclo.
- Dos destinos: **Exportación** y **Consumo local**.
- La banda de cajas vacías del proceso original queda fuera del alcance del prototipo; el conteo de cajas se hace por número de mandarinas.
