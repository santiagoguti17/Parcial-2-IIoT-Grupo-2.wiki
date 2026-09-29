# 11. Validación por simulación (CODESYS)

**Procedimiento:** compilar (F11) → `Online → Simulation` → Login → Start → abrir el HMI y ejecutar cada caso.

> ✏️ **COMPLETAR:** columna "Resultado obtenido" y capturas de evidencia después de ejecutar cada prueba.

| # | Prueba | Pasos | Resultado esperado | Resultado obtenido | Evidencia |
|---|---|---|---|---|---|
| 1 | Start/Stop | START → STOP (también con START/STOP físicos) | Sistema activo ON/OFF, piloto verde | ✏️ | ✏️ |
| 2 | E-STOP | START, COLOCAR, CV→EXPORT; E-STOP durante el movimiento | Motor OFF, piloto rojo, SystemActive cae | ✏️ | ✏️ |
| 3 | Exportación | START → COLOCAR → CV→EXPORT | IR-C → motor derecha → mandarina se desplaza → IR-E → motor OFF → Export +1 → mandarina desaparece → CV_Result = 0 | ✏️ | ✏️ |
| 4 | Local | START → COLOCAR → CV→LOCAL | Igual hacia la izquierda, Local +1 | ✏️ | ✏️ |
| 5 | Caja exportación llena | Llegar a 50 (se puede precargar `CTU_Export.CV = 49`) | Caja en rojo, piloto rojo, no inicia ciclos; NUEVA CAJA EXPORT → 0 | ✏️ | ✏️ |
| 6 | Caja local llena | Igual con local | Igual | ✏️ | ✏️ |
| 7 | CV inválido | START → COLOCAR → CV→ERROR | Alarma CV inválido, sin movimiento; RESET limpia | ✏️ | ✏️ |
| 8a | Timeout visión | START → COLOCAR → esperar 10 s | Alarma Timeout CV, sin movimiento | ✏️ | ✏️ |
| 8b | Timeout movimiento | SIMULAR ATASCO → START → COLOCAR → CV→EXPORT | Motor ON sin avance; a los 8 s alarma y motor OFF | ✏️ | ✏️ |
| 9 | Interlock | Observar durante todos los movimientos | Nunca los dos motores activos a la vez | ✏️ | ✏️ |

## Limitación conocida de la simulación por tiempo
Si el motor se detiene a mitad del recorrido (STOP o E-STOP), el temporizador de viaje se reinicia y el recorrido simulado empieza de nuevo. En el prototipo físico esto no ocurre, porque la llegada la determina el sensor real.
