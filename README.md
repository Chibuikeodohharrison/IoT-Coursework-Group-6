# IoT-Coursework-Group-6
ESP32-C3 sensor network: ESP-NOW → USB gateway → Python bridge → MQTT → Node-RED. Collective alarm, fair alarm-light sharing, remote thresholds and duty-cycled energy saving.

## Requirements
- 3 × ESP32-C3 boards (1 gateway, 2 sensors), USB cables
- Arduino IDE with Espressif ESP32 core 3.x (tested on 3.3.12)
- ArduinoJson 7 (Arduino Library Manager, gateway only)
- Python 3 with `pip`
- Mosquitto MQTT broker (tested on 2.1.2)
- Node.js LTS and Node-RED with `@flowfuse/node-red-dashboard`

## 1. Gateway
1. Open `gateway.ino`, select your ESP32-C3 board and COM port, and upload.
2. Open Serial Monitor at 115200 baud and note the MAC address in the
   `gateway_ready` line.
3. Close Serial Monitor (only one program can use the COM port).

## 2. Sensors
1. Open `sensor.ino`. If the gateway MAC differs from `70:AF:09:0D:DC:74`,
   update `gatewayMac[]`.
2. Set `#define SENSOR_ID 1` and upload to the first sensor.
3. Set `#define SENSOR_ID 2` and upload to the second sensor.
4. `DUTY_CYCLE 1` builds the light-sleep version; `DUTY_CYCLE 0` builds the
   always-awake baseline. All boards use ESP-NOW channel 1.

## 3. MQTT broker
Start Mosquitto on port 1883 (if it is already running as a Windows service,
skip this). Test it:

    mosquitto_sub -h 127.0.0.1 -t iot/test -v
    mosquitto_pub -h 127.0.0.1 -t iot/test -m "hello"

Anonymous access is for a trusted lab network only.

## 4. Serial-MQTT bridge
    python -m pip install -r requirements.txt
    python serial_mqtt_bridge.py --list-ports
    python serial_mqtt_bridge.py --port COM3 --broker 127.0.0.1

Replace COM3 with the gateway's port. Keep the bridge running.

## 5. Dashboard
1. Start Node-RED (`node-red`) and open http://localhost:1880.
2. Install `@flowfuse/node-red-dashboard` via Manage palette.
3. Import the flow file from this repo and click Deploy.
4. Set the MQTT broker to 127.0.0.1:1883 if prompted.

## 6. Check it works
- Telemetry appears on `iot/sensor/1/data` and `iot/sensor/2/data` every 5 s:

      mosquitto_sub -h 127.0.0.1 -t "iot/#" -v

- Change a threshold from the dashboard, or publish:

      mosquitto_pub -h 127.0.0.1 -t iot/command/threshold -m "{\"sensor_id\":1,\"threshold_c\":38.0}"

  and confirm a message on `iot/sensor/1/config_ack`.

