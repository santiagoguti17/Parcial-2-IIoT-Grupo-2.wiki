# 12. LADDER en OpenPLC (controlado por sensores)

- **Software:** OpenPLC Editor 4.2.1.
- **Placa:** ESP32-WROOM DevKit (30 pines), cargada por USB (CP2102).
- **Programa:** LADDER con **33 rungs**, cada uno comentado.
- **Comunicación:** Modbus TCP por Wi-Fi (servidor en el ESP32, puerto 502).

> **Estado:** este programa está **diseñado** pero, por falta de tiempo, **no se cargó en el ESP32** de la maqueta. El prototipo físico funciona con el firmware Arduino `motor_clasificador.ino` (ver [13. Prototipo físico](13-Prototipo-fisico#firmware-del-prototipo-motor_clasificadorino)). ✏️ **COMPLETAR:** indicar hasta dónde se llegó (¿se editó en OpenPLC Editor? ¿compiló? ¿se probó en el simulador del editor?).

> ✏️ **COMPLETAR:** capturas de los rungs en OpenPLC Editor: `![Rungs 1-8](images/openplc_ld_1.png)` …

## Qué cambia respecto a CODESYS
- La **llegada** la confirman los **sensores IR reales** (desaparecen los temporizadores de viaje).
- Se **acondicionan las entradas**: los FC-51 son activos en bajo y se invierten; START, STOP y E-STOP van con NC y pull-up, así que TRUE = pulsado.
- La **E-STOP** es un final de carrera que no se enclava solo: se enclava por software y se rearma con START (ISO 13850).
- El **reset de alarma** se hace con START, porque la maqueta no tiene HMI.
- **Cajas** = total ÷ 50 (automático).
- La visión llega por **Modbus** con **`CV_ID`**: solo se acepta un resultado nuevo.

## Rungs

### A. Acondicionamiento de entradas
| Rung | Función | Lógica |
|---|---|---|
| 1 | IR centro | `Sensor_Centro = NOT IN_IR_Centro` |
| 2 | IR local | `Sensor_Local = NOT IN_IR_Local` |
| 3 | IR exportación | `Sensor_Export = NOT IN_IR_Export` |
| 4 | Pulso de START | `Start_PB → R_TRIG_Start → Start_Pulso` (si el cable se rompe, no hay arranque automático) |
| 5 | E-STOP enclavado | `IN_EStop → S EmergencyStop` |

### B. Sistema
| Rung | Función | Lógica |
|---|---|---|
| 6 | Marcha/paro | `SystemActive = (Start_Pulso OR SystemActive) AND NOT Stop_PB AND NOT EmergencyStop` |
| 7 | Rearme E-STOP | `Start_Pulso AND EmergencyStop AND NOT IN_EStop → R EmergencyStop` (el rearme no arranca; hay que volver a pulsar START) |
| 8 | Reset de alarma | `ResetAlarm = Start_Pulso AND Alarm` |

### C. Ciclo y visión
| Rung | Función | Lógica |
|---|---|---|
| 9 | Inicio de ciclo | `SystemActive AND Sensor_Centro AND NOT CycleActive AND NOT Alarm → S CycleActive` |
| 10 | Decodificación | `CV_EsExport = (CV_Result = 1)`, `CV_EsLocal = (= 2)`, `CV_EsError = (> 2)`, `CV_Nuevo = (CV_ID <> CV_ID_Ultimo)` |
| 11 | Listo para visión | `Listo_CV = SystemActive AND CycleActive AND NOT MoveExport AND NOT MoveLocal AND NOT Alarm` |
| 12 | Decisión exportación | `Listo_CV AND CV_Nuevo AND CV_EsExport → S MoveExport` |
| 13 | Decisión local | `Listo_CV AND CV_Nuevo AND CV_EsLocal → S MoveLocal` |

### D. Alarmas y aceptación del resultado
| Rung | Función | Lógica |
|---|---|---|
| 14 | CV inválido | `Listo_CV AND CV_Nuevo AND CV_EsError → S Alm_CVInvalido` |
| 15 | Aceptar `CV_ID` | `Listo_CV AND CV_Nuevo AND (CV_EsExport OR CV_EsLocal OR CV_EsError) → MOVE CV_ID → CV_ID_Ultimo` |
| 16 | Timeout visión | `Listo_CV → TON_CVTimeout (10 s) → S Alm_TimeoutCV` |
| 17 | Timeout movimiento | `(Motor_Derecha OR Motor_Izquierda) → TON_MoveTimeout (8 s) → S Alm_TimeoutMov` |
| 18 | Alarma general | `Alarm = Alm_CVInvalido OR Alm_TimeoutCV OR Alm_TimeoutMov` |
| 19 | Reset (aborta ciclo) | `ResetAlarm → R` alarmas, `CycleActive`, `MoveExport`, `MoveLocal`, `Llegada_Export`, `Llegada_Local` |

### E. Motores con interlock
| Rung | Función | Lógica |
|---|---|---|
| 20 | Motor derecha | `Motor_Derecha = SystemActive AND MoveExport AND NOT Alarm AND NOT EmergencyStop AND NOT Llegada_Export AND NOT Motor_Izquierda` |
| 21 | Motor izquierda | `Motor_Izquierda = SystemActive AND MoveLocal AND NOT Alarm AND NOT EmergencyStop AND NOT Llegada_Local AND NOT Motor_Derecha` |
| 22 | Enable puente H | `Motor_Enable = Motor_Derecha OR Motor_Izquierda` |

### F. Llegada por sensores reales
| Rung | Función | Lógica |
|---|---|---|
| 23 | Llegada exportación | `MoveExport AND Sensor_Export → S Llegada_Export` |
| 24 | Llegada local | `MoveLocal AND Sensor_Local → S Llegada_Local` |

Solo cuenta una llegada si el PLC ordenó moverse hacia ese lado.

### G. Contadores y cajas
| Rung | Función | Lógica |
|---|---|---|
| 25 | Contador exportación | `Llegada_Export → R_TRIG_Export → CTU_Export → CV = TotalExport` |
| 26 | Contador local | `Llegada_Local → R_TRIG_Local → CTU_Local → CV = TotalLocal` |
| 27 | Cajas exportación | `CajasExport = TotalExport DIV 50`, `MandarinasCajaExport = TotalExport MOD 50` |
| 28 | Cajas local | `CajasLocal = TotalLocal DIV 50`, `MandarinasCajaLocal = TotalLocal MOD 50` |

### H. Fin de ciclo
| Rung | Función | Lógica |
|---|---|---|
| 29 | Descarga | `(Llegada_Export OR Llegada_Local) → TON_Descarga (1 s) → FinCiclo` |
| 30 | Resets | `FinCiclo → R MoveExport, MoveLocal, CycleActive, Llegada_Export, Llegada_Local` |
| 31 | Limpiar visión | `(FinCiclo OR ResetAlarm) → MOVE 0 → CV_Result; MOVE CV_ID → CV_ID_Ultimo` |

### I. Pilotos
| Rung | Función | Lógica |
|---|---|---|
| 32 | Piloto verde | `Piloto_Verde = SystemActive` |
| 33 | Piloto rojo | `Piloto_Rojo = Alarm OR EmergencyStop` |

## Configuración del dispositivo en el editor
- **Board:** ESP32 · **Port:** COM del CP2102.
- **Pin mapping:** DIN = 32, 33, 25, 34, 35, 27 (`%IX0.0–0.5`) · DOUT = 18, 19, 21, 22, 23 (`%QX0.0–0.4`).
- **Modbus TCP:** interfaz WiFi, SSID/contraseña del hotspot, IP por DHCP.
