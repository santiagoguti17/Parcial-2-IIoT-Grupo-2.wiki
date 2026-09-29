# 3. Requisitos

## Requisitos mínimos del enunciado y cómo se cumplen

| # | Requisito | Cómo lo cumple la solución |
|---|---|---|
| R1 | Automatizar el proceso con PLC, sensores y actuadores | CODESYS (PLC simulado) y ESP32 con OpenPLC; 3 sensores IR; motor con puente H; pilotos LED |
| R2 | Iniciar y parar en emergencia desde un HMI **y** con interruptores físicos | HMI de CODESYS con START, STOP y E-STOP; en la maqueta, pulsadores START/STOP y final de carrera como E-STOP |
| R2b | Pilotos de funcionamiento y de anomalía | Piloto verde = sistema activo; piloto rojo = alarma o emergencia |
| R3 | HMI en CODESYS que muestre en tiempo real las etapas (animaciones), sensores y actuadores (indicadores) | CODESYS Visualization: mandarina animada, sensores, motor, visión, contadores, alarmas |
| R3b | Programación en LADDER con aproximación **controlada por tiempo** | 27 redes LD en CODESYS; la llegada se simula con temporizadores TON |
| R4 | Prototipo funcional con OpenPLC, sensores y actuadores reales, aproximación **controlada por sensores** | **Parcial.** LADDER de 33 rungs para OpenPLC Editor 4.2.1 diseñado con sensores IR ([12](12-LADDER-OpenPLC)). La maqueta funciona con el ESP32, el puente H y el motor reales bajo un firmware Arduino comandado por la visión ([13](13-Prototipo-fisico)); OpenPLC y los sensores no se alcanzaron a desplegar |
| — | Conteo de cajas (rúbrica) | Contador por destino; 50 mandarinas = 1 caja |

## Requisitos funcionales definidos por el equipo

| # | Requisito |
|---|---|
| RF1 | El motor no puede moverse si el sistema no está activo. |
| RF2 | La parada de emergencia detiene el motor de inmediato y tiene prioridad sobre cualquier orden. |
| RF3 | Nunca pueden activarse los dos sentidos del motor a la vez (interlock). |
| RF4 | Un resultado de visión inválido no produce movimiento y genera alarma. |
| RF5 | Si la visión no responde en un tiempo máximo, se genera alarma. |
| RF6 | Si la mandarina no llega al extremo en un tiempo máximo, se genera alarma y se apaga el motor. |
| RF7 | Cada mandarina se cuenta una sola vez (detección por flanco). |
| RF8 | Cada 50 mandarinas en un destino se cuenta una caja. |
| RF9 | Un resultado de visión antiguo no puede reutilizarse en un ciclo nuevo (identificador `CV_ID`). |

## Requisitos no funcionales

- Comunicación PC–PLC con un protocolo industrial abierto (Modbus TCP).
- Lógica documentada por redes o rungs.
- Componentes de bajo costo y de prototipado rápido.
