# ESP32 Thermostat Auto-Off Controller

## Project Purpose

This project creates an automated system that physically turns OFF an existing thermostat when the room temperature exceeds a specified threshold. Using an ESP32 microcontroller, a DHT11 temperature sensor, and a servo motor, the system monitors room temperature and mechanically flips the thermostat switch to the OFF position when it gets too warm, preventing unnecessary heating.

The key insight is that this doesn't replace your thermostat - it works alongside it to automatically turn it OFF when the room reaches your desired maximum temperature, saving energy and preventing overheating.

## Hardware Requirements

- ESP32 Development Board
- DHT11 Temperature/Humidity Sensor
- SG90 9g Micro Servo
- Jumper wires
- USB cable for power and programming

### Wiring Connections

#### DHT11 Sensor
- VCC (Middle pin) → 3.3V or 5V on ESP32
- GND (Top pin) → GND on ESP32
- Signal (Bottom pin) → GPIO4 (D4) on ESP32

#### SG90 Servo
- Red wire → VIN (5V) on ESP32
- Brown wire → GND on ESP32
- Orange wire → GPIO12 (D12) on ESP32

## Software Setup

### 1. Create Python Virtual Environment

```bash
# Navigate to your project directory
cd /path/to/your/project

# Create virtual environment
python3 -m venv venv

# Activate virtual environment
# On macOS/Linux:
source venv/bin/activate
# On Windows:
# venv\Scripts\activate

# Install ESPHome
pip install esphome
```

**For detailed ESPHome installation instructions and alternative methods, see the official documentation:**
https://esphome.io/guides/getting_started_command_line/#bonus-esphome-device-builder

### 2. Project Structure

After cloning/downloading this repository, your project structure should be:

```
/ESPHome-Thermostat/
├── venv/                    (created after step 1)
├── config/
│   ├── thermostat.yaml     (provided - main configuration)
│   └── secrets.yaml        (you need to create this)
├── README.md
├── plan.md
└── wiring diagrams...
```

### 3. Create WiFi Secrets File

Copy the example file and add your WiFi credentials:

```bash
# Copy the example file
cp config/secrets.yaml.example config/secrets.yaml

# Edit with your actual WiFi credentials
# Replace "YourWiFiNetworkName" and "YourWiFiPassword" with your values
```

Your `config/secrets.yaml` should look like:

```yaml
wifi_ssid: "YourActualNetworkName"
wifi_password: "YourActualPassword"
```

**Note:** `secrets.yaml` is already in `.gitignore` to keep your WiFi credentials private.

### 4. Run ESPHome Configuration

```bash
# Use the provided configuration
esphome run config/thermostat.yaml

# Note: No need to run 'esphome wizard' - 
# the thermostat.yaml configuration is already provided
```

### 5. Upload to ESP32

```bash
# Compile and upload (first time via USB)
esphome run config/thermostat.yaml

# After initial upload, OTA updates are available
# The device will appear at thermostat.local
```

### 6. Access Web Interface

Once uploaded, access the web interface at `http://<esp32-ip-address>` to monitor and control the system.

## Web Interface Controls

### Operational Controls

1. **Automation Enabled** (Switch)
   - ON: System automatically flips thermostat when temperature threshold is exceeded
   - OFF: Disables automatic triggering (manual control only)
   - Default: ON

2. **Temperature** (Sensor Display)
   - Shows current room temperature in real-time
   - Updates every 5 seconds
   - Displays in Celsius with 1 decimal precision

3. **Flip Thermostat at Temperature** (Number Input)
   - Set the temperature threshold that triggers the servo
   - Range: 15°C to 35°C
   - Default: 24°C
   - When room temperature exceeds this value, the servo activates

4. **Last Flip Time** (Text Display)
   - Shows when the thermostat was last flipped
   - Displays "Never" if not yet triggered
   - Format: "X seconds/minutes/hours ago"
   - Updates every 10 seconds

5. **Cooldown Active** (Binary Indicator)
   - ON: System is in 5-minute cooldown period after flipping
   - OFF: System is ready to flip if temperature exceeds threshold
   - Prevents rapid on/off cycling

### Testing Controls

6. **Test LED** (Switch)
   - Toggles the onboard LED (GPIO2)
   - Used to verify ESP32 is responding

7. **Test Servo** (Switch)
   - ON: Moves servo to 50% position
   - OFF: Moves servo to -50% position
   - Quick test of servo movement

8. **Test Servo Position** (Slider)
   - Manual control of servo position
   - Range: -100% to +100%
   - For precise servo positioning during setup

9. **Reset Cooldown (Testing)** (Button) - *Planned feature*
   - Resets the 5-minute cooldown timer
   - Allows immediate re-triggering for testing

## How It Works

1. **Temperature Monitoring**: The DHT11 sensor reads temperature every 5 seconds

2. **Trigger Conditions**: The servo activates when:
   - Automation is enabled
   - Temperature ≥ set threshold (default 24°C)
   - At least 5 minutes have passed since last activation (or never activated)

3. **Servo Action**: When triggered:
   - Servo moves to 50% position (flips thermostat OFF)
   - Waits 2 seconds
   - Returns to neutral (0%) position
   - Waits 2 seconds
   - Detaches (stops sending signal to prevent jitter)

4. **Cooldown Period**: After flipping, system enters 5-minute cooldown to prevent rapid cycling

## Troubleshooting

### Temperature Not Reading
- Check DHT11 wiring (especially pull-up on data line)
- Verify GPIO4 (D4) connection
- Look for "Communication failed" errors in logs

### Servo Not Moving
- Ensure 5V power is connected (VIN pin)
- Check orange signal wire on GPIO12 (D12)
- Test with "Test Servo" switch
- Verify servo isn't mechanically blocked

### Automation Not Triggering
- Confirm "Automation Enabled" is ON
- Check temperature is above threshold
- Verify cooldown period has expired (5 minutes)
- Monitor logs: `esphome logs config/thermostat.yaml`

### Viewing Debug Information
```bash
# View live logs
esphome logs config/thermostat.yaml

# Look for these debug messages:
# "Temp: XX.X°C, Threshold: XX.X°C, Time since: XXX"
# "CONDITIONS MET! Triggering servo flip"
```

## Safety Notes

- The servo physically interacts with your thermostat - ensure mounting is secure
- System includes 5-minute cooldown to prevent mechanical wear
- Manual override always available via "Automation Enabled" switch
- Test thoroughly before leaving unattended

## Configuration Files

- `config/thermostat.yaml` - Main ESPHome configuration
- `config/secrets.yaml` - WiFi credentials (not tracked in git)

## Future Enhancements

- Add minimum temperature threshold for two-way control
- Implement scheduling for different temperature thresholds at different times
- Add MQTT integration for Home Assistant
- Include battery backup for power outages