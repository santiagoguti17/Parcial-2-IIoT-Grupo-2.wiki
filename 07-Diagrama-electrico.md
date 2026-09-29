# 7. Diagrama eléctrico

> ✏️ **COMPLETAR:** insertar el esquema eléctrico dibujado (Fritzing, KiCad, draw.io…) y fotos del cableado real:
> `![Diagrama eléctrico](images/diagrama_electrico.png)`

## Tabla de conexiones al PLC (ESP32 DevKit 30 pines)

### Entradas
| Dirección | GPIO | Dispositivo | Conexión | Lógica |
|---|---|---|---|---|
| `%IX0.0` | 32 | Pulsador START (NC) | GPIO–NC–GND, pull-up 10 kΩ a 3.3 V | 1 = pulsado |
| `%IX0.1` | 33 | Pulsador STOP (NC) | GPIO–NC–GND, pull-up 10 kΩ a 3.3 V | 1 = pulsado |
| `%IX0.2` | 25 | Final de carrera E-STOP (COM–NC) | GPIO–NC–GND, pull-up 10 kΩ a 3.3 V | 1 = accionado |
| `%IX0.3` | 34 | FC-51 IR Centro | VCC 3.3 V, GND, OUT → GPIO | 0 = detecta |
| `%IX0.4` | 35 | FC-51 IR Local | VCC 3.3 V, GND, OUT → GPIO | 0 = detecta |
| `%IX0.5` | 27 | FC-51 IR Export | VCC 3.3 V, GND, OUT → GPIO | 0 = detecta |

### Salidas
| Dirección | GPIO | Dispositivo | Conexión |
|---|---|---|---|
| `%QX0.0` | 18 | L298N IN1 | Motor hacia EXPORT |
| `%QX0.1` | 19 | L298N IN2 | Motor hacia LOCAL |
| `%QX0.2` | 21 | L298N ENA | Habilitación del puente H |
| `%QX0.3` | 22 | LED verde | GPIO → 220 Ω → LED → GND |
| `%QX0.4` | 23 | LED rojo | GPIO → 220 Ω → LED → GND |

## Esquema en texto

### Alimentación y tierra común
```text
Batería 7.4 V (+) ──[interruptor]── L298N 12V (VS)
Batería 7.4 V (−) ───────────────── L298N GND ──┬── ESP32 GND
                                                ├── GND de los 3 FC-51
                                                ├── GND de pulsadores y final de carrera
                                                └── cátodos de los LEDs
ESP32 VIN (5 V del USB) ─────────── L298N 5V   (sin jumper de 5 V en el L298N)
ESP32 3V3 ───────────────────────── VCC de los FC-51 y de las pull-ups
ESP32 ◄── USB-C ── PC
```

### Puente H y motor
```text
GPIO18 ── IN1     OUT1 ──┐
GPIO19 ── IN2     OUT2 ──┴── Motor DC (banda)
GPIO21 ── ENA
```
| IN1 | IN2 | Acción |
|---|---|---|
| 0 | 0 | Motor detenido |
| 1 | 0 | Derecha → EXPORT |
| 0 | 1 | Izquierda → LOCAL |
| 1 | 1 | **Prohibido** (lo impide el interlock) |

### Pulsadores NC y final de carrera
```text
3V3 ──[10 kΩ]──┬── GPIO 32 / 33 / 25
               │
             [NC]
               │
              GND
```
En reposo el contacto está cerrado (GPIO = 0); al accionarlo se abre (GPIO = 1). Si se corta el cable, el GPIO también lee 1 → el sistema se detiene (**falla segura**).

### Sensores FC-51
```text
FC-51 VCC ── 3V3     FC-51 GND ── GND     FC-51 OUT ── GPIO 34 / 35 / 27
```
Salida activa en bajo (0 = objeto detectado). Distancia ajustada con el potenciómetro de cada módulo.

### LEDs
```text
GPIO22 ──[220 Ω]──►|── GND   (verde)
GPIO23 ──[220 Ω]──►|── GND   (rojo)
```

## Consideraciones
- **Tierra común** entre batería, L298N y ESP32 (obligatoria para que el L298N reconozca las señales del ESP32).
- Los FC-51 se alimentan a 3.3 V para que su salida no supere el nivel lógico del ESP32.
- GPIO evitados: 0, 2, 5, 12, 15 (pines de arranque), 1 y 3 (USB serie), 6–11 (flash).
