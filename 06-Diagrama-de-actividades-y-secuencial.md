# 6. Diagrama de actividades y diagrama secuencial

## Diagrama de actividades del ciclo

```mermaid
flowchart TD
    A([Inicio]) --> B{¿START y sin<br/>E-STOP?}
    B -- No --> B
    B -- Sí --> C[SystemActive = 1<br/>Piloto verde ON]
    C --> D{¿Mandarina en<br/>IR Centro?}
    D -- No --> D
    D -- Sí --> E[CycleActive = 1<br/>Listo_CV = 1]
    E --> F{¿Resultado de visión<br/>nuevo antes de 10 s?}
    F -- No --> AL1[Alarma: timeout visión]
    F -- Sí --> G{CV_Result}
    G -- 3 / inválido --> AL2[Alarma: CV inválido]
    G -- 1 Exportación --> H[MoveExport<br/>Motor derecha]
    G -- 2 Local --> I[MoveLocal<br/>Motor izquierda]
    H --> J{¿IR Export antes<br/>de 8 s?}
    I --> K{¿IR Local antes<br/>de 8 s?}
    J -- No --> AL3[Alarma: timeout movimiento]
    K -- No --> AL3
    J -- Sí --> L[Motor OFF<br/>Contador Export +1]
    K -- Sí --> M[Motor OFF<br/>Contador Local +1]
    L --> N[Cajas = total ÷ 50]
    M --> N
    N --> O[Descarga 1 s → FinCiclo<br/>CV_Result = 0]
    O --> D
    AL1 --> P[Motor OFF · Piloto rojo]
    AL2 --> P
    AL3 --> P
    P --> Q{¿Reset alarma?}
    Q -- No --> Q
    Q -- Sí --> D
```

En cualquier momento, **E-STOP** o **STOP** hacen `SystemActive = 0` y apagan el motor.

## Diagrama secuencial (prototipo físico)

```mermaid
sequenceDiagram
    actor Op as Operador
    participant IR as Sensores IR
    participant PLC as ESP32 + OpenPLC
    participant PY as PC Python + visión
    participant M as Puente H + motor

    Op->>PLC: START
    PLC-->>Op: Piloto verde ON
    Op->>IR: Coloca mandarina en el centro
    IR->>PLC: IR Centro = detecta
    PLC->>PLC: CycleActive = 1, Listo_CV = 1
    loop cada 0.2 s
        PY->>PLC: Lee coil Listo_CV (Modbus FC01)
    end
    PY->>PY: Captura imagen y clasifica
    PY->>PLC: Escribe CV_Result y CV_ID (Modbus FC16)
    PLC->>PLC: Valida (CV_ID nuevo, sin alarma, sin E-STOP)
    PLC->>M: Motor derecha (export) o izquierda (local)
    IR->>PLC: IR del extremo = detecta
    PLC->>M: Motor OFF
    PLC->>PLC: Contador +1, cajas = total ÷ 50
    PLC->>PLC: 1 s después: FinCiclo, CV_Result = 0
```

## Estados del sistema

```mermaid
stateDiagram-v2
    [*] --> Inactivo
    Inactivo --> Activo: START (sin E-STOP)
    Activo --> Inactivo: STOP / E-STOP
    Activo --> EsperandoCV: IR Centro
    EsperandoCV --> MoviendoExport: CV=1 (nuevo)
    EsperandoCV --> MoviendoLocal: CV=2 (nuevo)
    EsperandoCV --> Alarma: CV=3 o timeout 10 s
    MoviendoExport --> Descarga: IR Export
    MoviendoLocal --> Descarga: IR Local
    MoviendoExport --> Alarma: timeout 8 s
    MoviendoLocal --> Alarma: timeout 8 s
    Descarga --> Activo: 1 s (FinCiclo)
    Alarma --> Activo: Reset
```
