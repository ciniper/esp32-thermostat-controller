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

## ESP32 DevKit Pinout (Common 30-pin version)
```
                    ESP32 DevKit
                  ┌─────────────┐
            3V3 ──┤ •         • ├── VIN (5V)
             EN ──┤ •         • ├── GND  ← Connect Brown wire here
         GPIO36 ──┤ •         • ├── GPIO23
         GPIO39 ──┤ •         • ├── GPIO22
         GPIO34 ──┤ •         • ├── GPIO1 (TX)
         GPIO35 ──┤ •         • ├── GPIO3 (RX)
         GPIO32 ──┤ •         • ├── GPIO21
         GPIO33 ──┤ •         • ├── GND
         GPIO25 ──┤ •         • ├── GPIO19
         GPIO26 ──┤ •         • ├── GPIO18  ← Connect Orange wire here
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
                  
Note: VIN pin provides 5V when powered via USB
```

## Wiring Connections

| SG90 Wire | Color  | ESP32 Pin | Description |
|-----------|--------|-----------|-------------|
| Signal    | Orange | GPIO18    | PWM control signal (3.3V logic) |
| Power     | Red    | VIN       | 5V power supply |
| Ground    | Brown  | GND       | Common ground |

## Important Notes

1. **Power Requirements**
   - SG90 requires 4.8-6V (typically 5V)
   - Current draw: ~200mA when moving, ~10mA idle
   - ESP32's VIN pin provides 5V when powered via USB

2. **Signal Compatibility**
   - SG90 accepts 3.3V logic signals
   - No level shifter needed between ESP32 and servo

3. **PWM Settings**
   - Frequency: 50 Hz (20ms period)
   - Pulse width: 0.5ms to 2.5ms
   - Neutral position: ~1.5ms

4. **Alternative GPIO Pins**
   - Any PWM-capable pin can be used
   - Good alternatives: GPIO19, GPIO21, GPIO22, GPIO23
   - Avoid: GPIO0, GPIO6-11 (connected to flash)

## Safety Tips
- If servo jitters or ESP32 resets, power supply may be insufficient
- For multiple servos, use external 5V power supply
- Connect grounds together when using external power