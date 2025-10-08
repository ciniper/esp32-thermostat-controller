# SG90 Servo Wiring Diagram for ESP32

## SG90 Servo Pinout
```
SG90 Servo (looking at wires)
┌─────────────┐
│             │
│    SG90     │
│             │
└─┬─┬─┬───────┘
  │ │ │
  │ │ └── Brown (Ground/GND)
  │ └──── Red (Power +5V)
  └────── Orange (Signal/PWM)
```

## ESP32 DevKit Pinout
```
                    ESP32 DevKit
                  ┌─────────────┐
            3V3 ──┤ •         • ├── VIN  ← Connect Red wire here
             EN ──┤ •         • ├── GND  ← Connect Brown wire here
         GPIO36 ──┤ •         • ├── GPIO23
         GPIO39 ──┤ •         • ├── GPIO22
         GPIO34 ──┤ •         • ├── GPIO1 (TX)
         GPIO35 ──┤ •         • ├── GPIO3 (RX)
         GPIO32 ──┤ •         • ├── GPIO21
         GPIO33 ──┤ •         • ├── GND
         GPIO25 ──┤ •         • ├── GPIO19
         GPIO26 ──┤ •         • ├── GPIO18
         GPIO27 ──┤ •         • ├── GPIO5
         GPIO14 ──┤ •         • ├── GPIO17
         GPIO12 ──┤ •         • ├── GPIO16
            GND ──┤ •         • ├── GPIO4
         GPIO13 ──┤ •         • ├── GPIO0
         GPIO9  ──┤ • USB     • ├── GPIO2
        GPIO10  ──┤ • Port    • ├── GPIO15
        GPIO11  ──┤ •         • ├── GPIO8
            VIN ──┤ •         • ├── GPIO7
                  └─────────────┘
                  
Note: Orange wire connects to GPIO12 (left side)
```

## Wiring Connections

| SG90 Wire | Color  | ESP32 Pin | Description |
|-----------|--------|-----------|-------------|
| Signal    | Orange | GPIO12    | PWM control signal (3.3V logic) |
| Power     | Red    | VIN       | 5V power supply |
| Ground    | Brown  | GND       | Common ground |

