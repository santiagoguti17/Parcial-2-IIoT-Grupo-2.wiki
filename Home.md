# Clasificador automático de mandarinas — Parcial 2 IIoT · Grupo 2

**Automatización y Control de Procesos · Internet Industrial de las Cosas — Universidad de La Sabana, 2026-2**

Automatización de la línea de empaque de mandarinas de **Fruver 1A S.A.**: las mandarinas se clasifican entre **Exportación** y **Consumo local** mediante **visión por computador**, un **PLC** y una **banda transportadora bidireccional**. Cada 50 mandarinas en un destino corresponden a una caja.

La solución se valida en dos niveles:

| Nivel | Plataforma | Aproximación | Qué se demuestra |
|---|---|---|---|
| Simulación | **CODESYS V3.5 SP22 Patch 3** — LADDER + HMI (Visualization) | **Controlado por tiempo** | Lógica completa, HMI animado, conteo, alarmas |
| Prototipo | **ESP32** + puente H + motor, con firmware Arduino (`motor_clasificador.ino`). LADDER **OpenPLC Editor 4.2.1** diseñado, pendiente de desplegar | Diseño **controlado por sensores** | Banda bidireccional real comandada por Wi-Fi según la clasificación |
| Visión por computador | **YOLOE-26n-seg + ByteTrack + detector de manchas + Laya Vision** ([repositorio](https://github.com/Limao0521/VISION_MANDARINAS)) | Tiempo real (cámara del celular → PC con GPU) | Decisión EXPORT/LOCAL por tamaño y manchas, publicada por Modbus TCP |

```mermaid
flowchart LR
    CAM[Cámara del celular] -- HTTPS / WebSocket --> PC[PC · Python<br/>YOLOE + Laya Vision]
    PC -- "Modbus TCP :502 (servidor)" --> CS[CODESYS / PLC<br/>Modbus master]
    PC -- "TCP :8080 · E / L / S" --> ESP[ESP32<br/>firmware Arduino]
    ESP --> HB[Puente H L298N] --> M((Motor banda<br/>bidireccional))
```

## Contenido

1. [Introducción](01-Introduccion)
2. [Descripción del proceso](02-Descripcion-del-proceso)
3. [Requisitos](03-Requisitos)
4. [Arquitectura propuesta](04-Arquitectura-propuesta)
5. [Restricciones de diseño y estándares](05-Restricciones-y-estandares)
6. [Diagrama de actividades y secuencial](06-Diagrama-de-actividades-y-secuencial)
7. [Diagrama eléctrico](07-Diagrama-electrico)
8. [Definición de variables](08-Definicion-de-variables)
9. [LADDER en CODESYS](09-LADDER-CODESYS)
10. [HMI en CODESYS](10-HMI-CODESYS)
11. [Validación por simulación](11-Validacion-por-simulacion)
12. [LADDER en OpenPLC](12-LADDER-OpenPLC)
13. [Prototipo físico](13-Prototipo-fisico)
14. [Visión por computador y comunicación con el PLC](14-Modbus-y-vision-por-computador)
    - 14.1 [Selección del modelo de visión](14-1-Seleccion-del-modelo-de-vision)
    - 14.2 [Sistema de visión en tiempo real](14-2-Sistema-de-vision-en-tiempo-real)
15. [Validación física](15-Validacion-fisica)
16. [Resultados y limitaciones](16-Resultados-y-limitaciones)
17. [Equipo: roles y contribuciones](17-Equipo-roles-y-contribuciones)
18. [Uso de herramientas de IA](18-Uso-de-herramientas-de-IA)
19. [Referencias](19-Referencias)
20. [Video y archivos del proyecto](20-Video-y-archivos)

## Entregables

| Entregable | Enlace |
|---|---|
| Video demostrativo (≤ 10 min) | [Video](https://unisabanaedu-my.sharepoint.com/:v:/g/personal/santiagourro_unisabana_edu_co/IQAP7AsBRY_1T7HMXbFZYotGAZyc78ws2nes3SWEU5K1N08?e=dIMFXY&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)|
| Proyecto OpenPLC (.zip) | [Carpeta OpenPLC](https://github.com/santiagoguti17/Parcial-2-IIoT-Grupo-2/tree/main/Clasificador_OpenPLC) |
| Repositorio de visión por computador | [github.com/Limao0521/VISION_MANDARINAS](https://github.com/Limao0521/VISION_MANDARINAS) |
| Proyecto CODESYS (.zip | [CodeSys](https://github.com/santiagoguti17/Parcial-2-IIoT-Grupo-2/blob/main/Clasificador_mandarinas.project) |

## Equipo

| Integrante |
|---|
| Santiago Gutiérrez de Piñeres |
| Luis Mario Ramírez |
| Santiago Urrego |
