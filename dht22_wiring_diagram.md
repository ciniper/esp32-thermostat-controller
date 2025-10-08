# DHT22/DHT11 to ESP32 Wiring Diagram

## ESP32 Pinout (Common DevKit Board)
```
                          ESP32 DevKit
                    ┌─────────────────────┐
                    │                     │
               3V3 ─┤●                   ●├─ VIN
               GND ─┤● ← Connect DHT GND ●├─ GND
               D15 ─┤●                   ●├─ D13
                D2 ─┤●                   ●├─ D12
                D4 ─┤● ← Connect DHT Data●├─ D14
               RX2 ─┤●                   ●├─ D27
               TX2 ─┤●                   ●├─ D26
                D5 ─┤●                   ●├─ D25
               D18 ─┤●                   ●├─ D33
               D19 ─┤●                   ●├─ D32
               D21 ─┤●                   ●├─ D35
               RX0 ─┤●                   ●├─ D34
               TX0 ─┤●                   ●├─ VN
               D22 ─┤●                   ●├─ VP
               D23 ─┤●                   ●├─ EN
                    │                     │
                    │      [USB PORT]     │
                    └─────────────────────┘
```

## DHT22/DHT11 Sensor Pinout (3-Pin Version)
```
        DHT22/DHT11 (Front View)
        ┌─────────────────┐
        │  ############   │
        │  ############   │
        │  ############   │
        │  ############   │
        └─────────────────┘
         │   │   │
         │   │   └───── Pin 3: GND (-)
         │   └───────── Pin 2: DATA (Signal/Out)
         └───────────── Pin 1: VCC (+)
```

## Wiring Connections

### Connection Table (3-Pin DHT):
| DHT22/DHT11 Pin | ESP32 Pin | Wire Color (Suggested) |
|-----------------|-----------|------------------------|
| VCC (Pin 1)     | 3V3       | Red                    |
| DATA (Pin 2)    | GPIO4 (D4)| Yellow                 |
| GND (Pin 3)     | GND       | Black                  |

### Visual Wiring:
```
   DHT22/DHT11                          ESP32
   ┌─────────┐                    ┌─────────────┐
   │         │                    │             │
   │ VCC ●───┼────────────────────┤● 3V3        │
   │         │     (Red Wire)     │             │
   │ DATA ●──┼────────────────────┤● GPIO4 (D4) │
   │         │    (Yellow Wire)   │             │
   │ GND ●───┼────────────────────┤● GND        │
   │         │    (Black Wire)    │             │
   └─────────┘                    └─────────────┘
```

## Important Notes:

1. **Pull-up Resistor**: If your DHT module doesn't have a built-in pull-up resistor, add a 10kΩ resistor between VCC and DATA pins:
```
   VCC ●───────┬─────● 3.3V (ESP32)
               │
             [10kΩ]
               │
   DATA ●──────┴─────● GPIO4 (ESP32)
```

2. **Power**: Use 3.3V, not 5V, to power the DHT sensor when using ESP32
3. **GPIO4**: You can use other GPIO pins if needed, just update the YAML configuration
4. **Wire Length**: Keep wires under 20cm for best reliability

## Alternative GPIO Options:
If GPIO4 is not available, you can use:
- GPIO5
- GPIO12
- GPIO13
- GPIO14
- GPIO15
- GPIO16
- GPIO17
- GPIO18
- GPIO19
- GPIO21
- GPIO22
- GPIO23
- GPIO25
- GPIO26
- GPIO27
- GPIO32
- GPIO33

Avoid: GPIO0, GPIO2, GPIO6-11 (connected to flash), GPIO34-39 (input only)