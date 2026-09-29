# 8. Definición de variables

Atributos usados: **Entrada**, **Salida**, **Relé interno**, **Tiempo**, **Contador**, **Parámetro** (constante).

## 8.1 Variables en CODESYS (simulación)

| Nombre | Atributo | Tipo | Descripción |
|---|---|---|---|
| `Start_PB` | Entrada | BOOL | Pulsador START físico (simulado desde el HMI). TRUE = pulsado |
| `Stop_PB` | Entrada | BOOL | Pulsador STOP físico (simulado). TRUE = pulsado |
| `EmergencyStop` | Entrada | BOOL | Seta de emergencia (toggle en el HMI). TRUE = activada |
| `Sensor_Centro` | Entrada | BOOL | IR centro: hay mandarina (se activa con "Colocar mandarina") |
| `Sensor_Local` | Entrada | BOOL | IR extremo local (simulado por tiempo) |
| `Sensor_Export` | Entrada | BOOL | IR extremo exportación (simulado por tiempo) |
| `CV_Result` | Entrada | INT | Resultado de visión: 0 espera, 1 export, 2 local, 3 error |
| `HMI_Start` | Entrada | BOOL | Botón START del HMI |
| `HMI_Stop` | Entrada | BOOL | Botón STOP del HMI |
| `HMI_ResetAlarm` | Entrada | BOOL | Botón RESET ALARMA del HMI |
| `HMI_NuevaCajaLocal` | Entrada | BOOL | Botón NUEVA CAJA LOCAL (reinicia contador) |
| `HMI_NuevaCajaExport` | Entrada | BOOL | Botón NUEVA CAJA EXPORT (reinicia contador) |
| `HMI_ColocarMandarina` | Entrada | BOOL | Simulación: coloca una mandarina en el centro |
| `Sim_Atasco` | Entrada | BOOL | Simulación: impide la llegada para probar el timeout |
| `Motor_Derecha` | Salida | BOOL | Puente H, sentido exportación |
| `Motor_Izquierda` | Salida | BOOL | Puente H, sentido local |
| `Piloto_Verde` | Salida | BOOL | Sistema activo |
| `Piloto_Rojo` | Salida | BOOL | Alarma, emergencia o caja llena |
| `ExportBoxFull` | Salida | BOOL | Caja de exportación llena (50) |
| `LocalBoxFull` | Salida | BOOL | Caja local llena (50) |
| `SystemActive` | Relé interno | BOOL | Sistema en marcha (enclavado) |
| `CycleActive` | Relé interno | BOOL | Ciclo en curso (enclavado) |
| `MoveExport` | Relé interno | BOOL | Orden de mover hacia exportación |
| `MoveLocal` | Relé interno | BOOL | Orden de mover hacia local |
| `FinCiclo` | Relé interno | BOOL | Pulso de fin de ciclo |
| `Alarm` | Relé interno | BOOL | Alarma general (OR de alarmas) |
| `Alm_CVInvalido` | Relé interno | BOOL | Alarma: resultado de visión inválido |
| `Alm_TimeoutCV` | Relé interno | BOOL | Alarma: visión no respondió a tiempo |
| `Alm_TimeoutMov` | Relé interno | BOOL | Alarma: la mandarina no llegó a tiempo |
| `CV_EsEspera` / `CV_EsExport` / `CV_EsLocal` / `CV_EsError` | Relé interno | BOOL | Decodificación de `CV_Result` (=0, =1, =2, >2) |
| `Viaje_ms`, `Pos_Mandarina` | Relé interno | INT | Cálculo de la animación (0 a ±250 px) |
| `Mandarina_Oculta` | Relé interno | BOOL | Oculta la mandarina cuando cae en la caja |
| `TON_CVTimeout` | Tiempo | TON | Tiempo máximo esperando visión (10 s) |
| `TON_MoveTimeout` | Tiempo | TON | Tiempo máximo de movimiento (8 s) |
| `TON_ViajeExport` / `TON_ViajeLocal` | Tiempo | TON | Simulan el recorrido de la banda (5 s) |
| `TON_Descarga` | Tiempo | TON | Tiempo de descarga en la caja (1 s) |
| `R_TRIG_Export` / `R_TRIG_Local` | Relé interno | R_TRIG | Flanco de llegada para contar una sola vez |
| `CTU_Export` / `CTU_Local` | Contador | CTU | Mandarinas en la caja actual (PV = 50) |
| `CAPACIDAD_CAJA` | Parámetro | WORD | 50 |
| `T_VIAJE`, `T_TIMEOUT_CV`, `T_TIMEOUT_MOV`, `T_DESCARGA` | Parámetro | TIME | 5 s, 10 s, 8 s, 1 s |

## 8.2 Variables en OpenPLC (prototipo)

| Nombre | Dirección | Atributo | Tipo | Descripción |
|---|---|---|---|---|
| `Start_PB` | `%IX0.0` | Entrada | BOOL | Pulsador START NC con pull-up. TRUE = pulsado |
| `Stop_PB` | `%IX0.1` | Entrada | BOOL | Pulsador STOP NC con pull-up. TRUE = pulsado |
| `IN_EStop` | `%IX0.2` | Entrada | BOOL | Final de carrera E-STOP. TRUE = accionado |
| `IN_IR_Centro` | `%IX0.3` | Entrada | BOOL | FC-51 centro. FALSE = detecta |
| `IN_IR_Local` | `%IX0.4` | Entrada | BOOL | FC-51 local. FALSE = detecta |
| `IN_IR_Export` | `%IX0.5` | Entrada | BOOL | FC-51 exportación. FALSE = detecta |
| `Motor_Derecha` | `%QX0.0` | Salida | BOOL | L298N IN1 → exportación |
| `Motor_Izquierda` | `%QX0.1` | Salida | BOOL | L298N IN2 → local |
| `Motor_Enable` | `%QX0.2` | Salida | BOOL | L298N ENA |
| `Piloto_Verde` | `%QX0.3` | Salida | BOOL | Sistema activo |
| `Piloto_Rojo` | `%QX0.4` | Salida | BOOL | Alarma / emergencia |
| `SystemActive` | `%QX1.0` | Relé interno | BOOL | Sistema en marcha (coil Modbus 8) |
| `CycleActive` | `%QX1.1` | Relé interno | BOOL | Ciclo en curso (coil 9) |
| `Listo_CV` | `%QX1.2` | Relé interno | BOOL | PLC listo para recibir clasificación (coil 10) |
| `Alarm` | `%QX1.3` | Relé interno | BOOL | Alarma general (coil 11) |
| `EmergencyStop` | `%QX1.4` | Relé interno | BOOL | E-STOP enclavado por software (coil 12) |
| `MoveExport` | `%QX1.5` | Relé interno | BOOL | Orden hacia exportación (coil 13) |
| `MoveLocal` | `%QX1.6` | Relé interno | BOOL | Orden hacia local (coil 14) |
| `Sensor_Centro` | `%QX1.7` | Relé interno | BOOL | IR centro acondicionado, TRUE = detecta (coil 15) |
| `CV_Result` | `%MW0` | Entrada (Modbus) | INT | Escrito por Python: 1 export, 2 local, 3 error (holding 32) |
| `CV_ID` | `%MW1` | Entrada (Modbus) | INT | Identificador de clasificación (holding 33) |
| `TotalExport` | `%MW2` | Contador | INT | Total de mandarinas de exportación (holding 34) |
| `CajasExport` | `%MW3` | Contador | INT | Cajas de exportación completas (holding 35) |
| `MandarinasCajaExport` | `%MW4` | Contador | INT | Mandarinas en la caja actual, 0–49 (holding 36) |
| `TotalLocal` | `%MW5` | Contador | INT | Total local (holding 37) |
| `CajasLocal` | `%MW6` | Contador | INT | Cajas locales completas (holding 38) |
| `MandarinasCajaLocal` | `%MW7` | Contador | INT | Mandarinas en la caja local actual (holding 39) |
| `Sensor_Local`, `Sensor_Export` | — | Relé interno | BOOL | IR extremos acondicionados (TRUE = detecta) |
| `Start_Pulso` | — | Relé interno | BOOL | Flanco de subida de START |
| `ResetAlarm` | — | Relé interno | BOOL | Reset de alarmas (START con alarma activa) |
| `Llegada_Export`, `Llegada_Local` | — | Relé interno | BOOL | Llegada confirmada y enclavada |
| `FinCiclo` | — | Relé interno | BOOL | Pulso de fin de ciclo |
| `CV_EsExport`, `CV_EsLocal`, `CV_EsError`, `CV_Nuevo` | — | Relé interno | BOOL | Decodificación de visión y detección de ID nuevo |
| `Alm_CVInvalido`, `Alm_TimeoutCV`, `Alm_TimeoutMov` | — | Relé interno | BOOL | Alarmas individuales |
| `CV_ID_Ultimo` | — | Relé interno | INT | Último `CV_ID` aceptado |
| `R_TRIG_Start`, `R_TRIG_Export`, `R_TRIG_Local` | — | Relé interno | R_TRIG | Detección de flancos |
| `CTU_Export`, `CTU_Local` | — | Contador | CTU | Conteo total por destino |
| `TON_CVTimeout` | — | Tiempo | TON | 10 s esperando visión |
| `TON_MoveTimeout` | — | Tiempo | TON | 8 s máximo de movimiento |
| `TON_Descarga` | — | Tiempo | TON | 1 s de descarga |
