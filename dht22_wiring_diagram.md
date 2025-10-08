# DHT22 Temperature & Humidity Sensor Wiring Diagram for ESP32

## DHT22 Pinout (looking at the front)
```
DHT22 Sensor
┌─────────────────┐
│                 │
│      DHT22      │
│                 │
└─┬───┬───┬───┬───┘
  │   │   │   │
  1   2   3   4
  │   │   │   │
  │   │   │   └── Pin 4: Not Connected (NC)
  │   │   └────── Pin 3: Ground (GND) - Wire Color: Orange
  │   └────────── Pin 2: Power (VCC) - Wire Color: Yellow  
  └────────────── Pin 1: Signal/Data - Wire Color: Green
```

## ESP32 DevKit Pinout
```
                    ESP32 DevKit
                  ┌─────────────┐
            3V3 ──┤ •         • ├── VIN
             EN ──┤ •         • ├── GND  ← Connect Orange wire here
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
            GND ──┤ •         • ├── GPIO4  ← Connect Green wire here
         GPIO13 ──┤ •         • ├── GPIO0
         GPIO9  ──┤ • USB     • ├── GPIO2
        GPIO10  ──┤ • Port    • ├── GPIO15
        GPIO11  ──┤ •         • ├── GPIO8
            VIN ──┤ •         • ├── GPIO7
                  └─────────────┘
```

## Wiring Connections

| DHT22 Pin | Wire Color | ESP32 Pin | Description |
|-----------|------------|-----------|-------------|
| Pin 1 (Signal) | Green | GPIO4 | Data signal |
| Pin 2 (Power) | Yellow | 3V3 | 3.3V power supply |
| Pin 3 (Ground) | Orange | GND | Common ground |

## Visual Wiring
```
   DHT22                            ESP32
   ┌─────────┐                ┌─────────────┐
   │         │                │             │
   │ 1 ●─────┼────────────────┤● GPIO4      │ Green Wire (Signal)
   │         │                │             │
   │ 2 ●─────┼────────────────┤● 3V3        │ Yellow Wire (Power)
   │         │                │             │
   │ 3 ●─────┼────────────────┤● GND        │ Orange Wire (Ground)
   │         │                │             │
   └─────────┘                └─────────────┘
```