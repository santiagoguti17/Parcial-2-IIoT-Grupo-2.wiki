# 9. LADDER en CODESYS (controlado por tiempo)

- **Software:** CODESYS V3.5 SP22 Patch 3.
- **Dispositivo:** CODESYS Control Win V3 x64, ejecutado en **modo Simulación**.
- **Programa:** `PLC_PRG` en **Ladder Logic Diagram (LD)**, tarea cíclica `MainTask` (20 ms).
- **27 redes**, agrupadas en secciones y con título y comentario en cada red.

## Imágenes de Referencia

![Imagen del montaje](https://raw.githubusercontent.com/santiagoguti17/Parcial-2-IIoT-Grupo-2/main/images/CodeSys1.png)
![Imagen del montaje](https://raw.githubusercontent.com/santiagoguti17/Parcial-2-IIoT-Grupo-2/main/images/CodeSys2.png)
![Imagen del montaje](https://raw.githubusercontent.com/santiagoguti17/Parcial-2-IIoT-Grupo-2/main/images/CodeSys3.png)


Notación: `AND` = contactos en serie, `OR` = ramas en paralelo, `NOT` = contacto NC, `S`/`R` = bobina Set/Reset.

## Sección A — Sistema
| Red | Función | Lógica |
|---|---|---|
| 1 | Marcha/paro con enclavamiento | `SystemActive = (Start_PB OR HMI_Start OR SystemActive) AND NOT Stop_PB AND NOT HMI_Stop AND NOT EmergencyStop` |

## Sección B — Simulación de entrada
| Red | Función | Lógica |
|---|---|---|
| 2 | SIM: colocar mandarina | `HMI_ColocarMandarina AND NOT CycleActive → S Sensor_Centro` |

## Sección C — Ciclo y decisión
| Red | Función | Lógica |
|---|---|---|
| 3 | Inicio de ciclo | `SystemActive AND Sensor_Centro AND NOT CycleActive AND NOT Alarm AND NOT ExportBoxFull AND NOT LocalBoxFull → S CycleActive` |
| 4 | Decodificación de visión | `CV_EsEspera = (CV_Result = 0)`, `CV_EsExport = (= 1)`, `CV_EsLocal = (= 2)`, `CV_EsError = (> 2)` — bloques EQ/GT con EN/ENO |
| 5 | Decisión exportación | `CycleActive AND CV_EsExport AND NOT MoveExport AND NOT MoveLocal AND NOT Alarm → S MoveExport` |
| 6 | Decisión local | `CycleActive AND CV_EsLocal AND NOT MoveExport AND NOT MoveLocal AND NOT Alarm → S MoveLocal` |

## Sección D — Alarmas
| Red | Función | Lógica |
|---|---|---|
| 7 | CV inválido | `CycleActive AND CV_EsError → S Alm_CVInvalido` |
| 8 | Timeout visión | `SystemActive AND CycleActive AND NOT MoveExport AND NOT MoveLocal AND NOT Alarm → TON_CVTimeout (10 s) → S Alm_TimeoutCV` |
| 9 | Timeout movimiento | `(Motor_Derecha OR Motor_Izquierda) → TON_MoveTimeout (8 s) → S Alm_TimeoutMov` |
| 10 | Alarma general | `Alarm = Alm_CVInvalido OR Alm_TimeoutCV OR Alm_TimeoutMov` |
| 11 | Reset de alarma (aborta el ciclo) | `HMI_ResetAlarm → R` alarmas, `CycleActive`, `MoveExport`, `MoveLocal`, `Sensor_Centro`, `Sensor_Export`, `Sensor_Local` |

## Sección E — Motores con interlock
| Red | Función | Lógica |
|---|---|---|
| 12 | Motor derecha | `Motor_Derecha = SystemActive AND MoveExport AND NOT Alarm AND NOT EmergencyStop AND NOT Sensor_Export AND NOT Motor_Izquierda` |
| 13 | Motor izquierda | `Motor_Izquierda = SystemActive AND MoveLocal AND NOT Alarm AND NOT EmergencyStop AND NOT Sensor_Local AND NOT Motor_Derecha` |
| 14 | La mandarina sale del centro | `(Motor_Derecha OR Motor_Izquierda) → R Sensor_Centro` |

## Sección F — Simulación del recorrido (controlado por tiempo)
| Red | Función | Lógica |
|---|---|---|
| 15 | SIM: llegada a exportación | `Motor_Derecha AND NOT Sim_Atasco → TON_ViajeExport (5 s) → S Sensor_Export` |
| 16 | SIM: llegada a local | `Motor_Izquierda AND NOT Sim_Atasco → TON_ViajeLocal (5 s) → S Sensor_Local` |

## Sección G — Contadores
| Red | Función | Lógica |
|---|---|---|
| 17 | Contador exportación | `Sensor_Export → R_TRIG_Export → CTU_Export (PV = 50, RESET = HMI_NuevaCajaExport) → ExportBoxFull` |
| 18 | Contador local | `Sensor_Local → R_TRIG_Local → CTU_Local (PV = 50, RESET = HMI_NuevaCajaLocal) → LocalBoxFull` |

## Sección H — Fin de ciclo
| Red | Función | Lógica |
|---|---|---|
| 19 | Descarga | `(Sensor_Export OR Sensor_Local) → TON_Descarga (1 s) → FinCiclo` |
| 20 | Resets de fin de ciclo | `FinCiclo → R MoveExport, MoveLocal, CycleActive, Sensor_Export, Sensor_Local` |
| 21 | Limpiar visión | `(FinCiclo OR HMI_ResetAlarm) → MOVE 0 → CV_Result` |

## Sección I — Pilotos
| Red | Función | Lógica |
|---|---|---|
| 22 | Piloto verde | `Piloto_Verde = SystemActive` |
| 23 | Piloto rojo | `Piloto_Rojo = Alarm OR EmergencyStop OR ExportBoxFull OR LocalBoxFull` |

## Sección J — Animación del HMI
| Red | Función | Lógica |
|---|---|---|
| 24 | Animación hacia exportación | `Motor_Derecha → Viaje_ms = TIME_TO_INT(TON_ViajeExport.ET) → Pos_Mandarina = Viaje_ms / 20` (0 → +250 px) |
| 25 | Animación hacia local | `Motor_Izquierda → … → Pos_Mandarina = Viaje_ms / -20` (0 → −250 px) |
| 26 | Posición de reposo | `NOT Motor_Derecha AND NOT Motor_Izquierda AND NOT Sensor_Export AND NOT Sensor_Local → MOVE 0 → Pos_Mandarina` |
| 27 | Ocultar mandarina | `Mandarina_Oculta = NOT Sensor_Centro AND NOT Motor_Derecha AND NOT Motor_Izquierda AND NOT Sensor_Export AND NOT Sensor_Local` |

## Puntos clave del diseño
- **Interlock:** el contacto NC del motor contrario impide el estado prohibido del puente H.
- **Conteo por flanco:** R_TRIG garantiza que cada mandarina se cuente una sola vez.
- **Enclavamientos:** `CycleActive` y `MoveX` quedan enclavados (Set) aunque la mandarina salga del sensor.
- **Controlado por tiempo:** las redes 15 y 16 son las únicas que cambian en OpenPLC, donde las reemplazan los sensores reales.
