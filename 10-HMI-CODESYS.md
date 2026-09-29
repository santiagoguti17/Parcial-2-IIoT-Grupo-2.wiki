# 10. HMI en CODESYS Visualization

El HMI se desarrolló en **CODESYS Visualization** (objeto `HMI`) y se ejecuta en el entorno de CODESYS en modo simulación. Muestra en tiempo real las etapas del proceso, los sensores, los actuadores, la visión, las alarmas y los contadores.

![HMI1](https://raw.githubusercontent.com/santiagoguti17/Parcial-2-IIoT-Grupo-2/main/images/HMI1.PNG)
![HMI2](https://raw.githubusercontent.com/santiagoguti17/Parcial-2-IIoT-Grupo-2/main/images/HMI2.PNG)
![HMI3](https://raw.githubusercontent.com/santiagoguti17/Parcial-2-IIoT-Grupo-2/main/images/HMI3.PNG)

## Distribución

```text
+--------------------------------------------------------------------+
| CLASIFICADOR DE MANDARINAS                                         |
| [SISTEMA ACTIVO] [ALARMA]  [CV inválido][Timeout CV][Timeout mov]  |
|                                                                    |
| +--------+                    (🍊)                      +--------+ |
| | CAJA   |  ======================================= | CAJA   | |
| | LOCAL  |     (IR-L)           (IR-C)          (IR-E)  | EXPORT | |
| | nn/50  |                                             | nn/50  | |
| +--------+    [◄ MOTOR IZQ]              [MOTOR DER ►] +--------+ |
|                                                                    |
| CV_Result = n    [ESPERA] [EXPORT] [LOCAL] [ERROR]                 |
| OPERADOR:   [START] [STOP] [RESET ALARMA] [NUEVA CAJA L] [NUEVA CAJA E] [E-STOP] |
| SIMULACIÓN: [COLOCAR MANDARINA] [CV→EXPORT] [CV→LOCAL] [CV→ERROR] [ATASCO] [START fís.] [STOP fís.] |
+--------------------------------------------------------------------+
```

## Elementos y variables asociadas

| Elemento | Tipo | Variable | Recurso visual |
|---|---|---|---|
| Sistema activo | Indicador | `Piloto_Verde` | Cambio de color gris → verde |
| Alarma | Indicador | `Piloto_Rojo` | Gris → rojo |
| CV inválido / Timeout CV / Timeout mov | Indicadores | `Alm_CVInvalido`, `Alm_TimeoutCV`, `Alm_TimeoutMov` | Gris → naranja |
| Banda | Rectángulo | — | Estático |
| Mandarina | Elipse naranja | `Pos_Mandarina`, `Mandarina_Oculta` | **Movimiento** horizontal (±250 px) y **aparición/desaparición** |
| IR-L / IR-C / IR-E | Indicadores | `Sensor_Local`, `Sensor_Centro`, `Sensor_Export` | Gris → amarillo |
| Motor IZQ / DER | Indicadores | `Motor_Izquierda`, `Motor_Derecha` | Gris → verde |
| Caja LOCAL / EXPORT | Rectángulo con texto | `CTU_Local.CV`, `CTU_Export.CV`, `LocalBoxFull`, `ExportBoxFull` | **Texto** `nn/50` y rojo cuando está llena |
| CV_Result | Texto | `CV_Result` | Valor numérico en tiempo real |
| ESPERA / EXPORT / LOCAL / ERROR | Indicadores | `CV_EsEspera`, `CV_EsExport`, `CV_EsLocal`, `CV_EsError` | Cambio de color |
| START / STOP / RESET / NUEVA CAJA | Botones (Tap) | `HMI_Start`, `HMI_Stop`, `HMI_ResetAlarm`, `HMI_NuevaCaja…` | Pulsador momentáneo |
| E-STOP | Rectángulo (Toggle) | `EmergencyStop` | Enclavado; rojo intenso cuando está activo |
| COLOCAR MANDARINA | Botón (Tap) | `HMI_ColocarMandarina` | Simula el sensor central |
| CV → EXPORT / LOCAL / ERROR | Botones (Execute ST-Code) | `PLC_PRG.CV_Result := 1 / 2 / 3;` | Simulan lo que hará Python por Modbus |
| SIMULAR ATASCO | Rectángulo (Toggle) | `Sim_Atasco` | Permite probar el timeout de movimiento |
| START / STOP físico | Botones (Tap) | `Start_PB`, `Stop_PB` | Simulan los pulsadores físicos |

## Animación

- Mientras `Motor_Derecha` está activo, la posición de la mandarina se calcula a partir del tiempo transcurrido del temporizador de viaje (`TON_ViajeExport.ET / 20`), así que se desplaza hacia exportación. Hacia local, el divisor es negativo.
- La mandarina **aparece** al colocarla en el centro, **se desplaza** durante el movimiento, **se detiene** frente al sensor del extremo y **desaparece** al terminar la descarga (cayó en la caja). En ese momento el contador de la caja aumenta.

Secuencia visible: **detección → decisión → movimiento → llegada → incremento del contador**.
