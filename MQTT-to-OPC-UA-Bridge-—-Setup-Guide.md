## Overview
 
This guide documents the complete setup of a bridge that connects Shelly smart devices (publishing via MQTT) to an OPC UA server running on a Raspberry Pi. This allows any OPC UA client (e.g. UaExpert, TIA Portal, WinCC) to read live energy and sensor data from all lab devices.
 
```
Shelly Devices → MQTT Broker (Mosquitto) → mqtt2opcua Bridge → OPC UA Server → UaExpert / TIA Portal
```
 
---
 
## System Architecture
 
| Component | Description | IP Address |
|---|---|---|
| Raspberry Pi (MQTT Broker + OPC UA Server) | Mosquitto + mqtt2opcua | 192.168.0.210 |
| Windows Engineering PC | UaExpert OPC UA Client | 192.168.0.148 |
| Shelly Plug S (1PM-SW) | Smart plugs for energy monitoring | DHCP via WiFi |
| Shelly Pro 3EM | 3-phase energy meters | DHCP via WiFi |
| Shelly BLU Gateway (GW) | Bluetooth gateway for TRV + door sensors | DHCP via WiFi |
 
---
 
## Prerequisites
 
- Raspberry Pi with Raspberry Pi OS (tested on Python 3.11)
- Mosquitto MQTT broker installed
- Python 3 with `paho-mqtt` and `asyncua` libraries
- All Shelly devices configured to publish to the Mosquitto broker at `192.168.0.210:1883`
---
 
## Step 1 — Install and Configure Mosquitto
 
### Install
```bash
sudo apt update
sudo apt install mosquitto mosquitto-clients -y
```
 
### Configure to allow remote connections
```bash
sudo nano /etc/mosquitto/mosquitto.conf
```
 
Add these lines:
```
listener 1883
allow_anonymous true
```
 
### Enable and start
```bash
sudo systemctl enable mosquitto
sudo systemctl start mosquitto
```
 
### Verify it's running
```bash
mosquitto -v
```
Expected output:
```
mosquitto version 2.0.11 starting
Opening ipv4 listen socket on port 1883
Opening ipv6 listen socket on port 1883
mosquitto version 2.0.11 running
```
 
---
 
## Step 2 — Install mqtt2opcua Bridge
 
### Clone the repository
```bash
cd ~/Desktop/IoT-Basis-Schaltschrank
git clone https://github.com/k-satosi/mqtt2opcua
cd mqtt2opcua
```
 
### Install Python dependencies
```bash
pip install -r requirements.txt --break-system-packages
```
 
Dependencies required:
- `paho-mqtt`
- `asyncua`
---
 
## Step 3 — Verify MQTT Topics
 
Before configuring the bridge, verify the exact topic names your devices use by connecting MQTT Explorer (Windows) to `mqtt://192.168.0.210:1883`.
 
### Observed topic structure for Shelly devices:
 
| Device Type | MQTT Topic Pattern | Data |
|---|---|---|
| Plug S (1PM-SW) | `KA-C127_1PM-SW_101/status/switch:0` | `apower`, `voltage`, `current`, `temperature` |
| Pro 3EM | `KA-C127_3EM_120/status/em:0` | `a_act_power`, `a_voltage`, `a_current` (3 phases) |
| Pro 3EM energy data | `KA-C127_3EM_120/status/emdata:0` | `a_total_act_energy`, totals |
| BLU Gateway | `KA-C127_GW_150/status` | `blutrv`, `bthomesensor`, `bthomedevice` |
 
### Example payload from Plug S:
```json
{
  "id": 0,
  "source": "init",
  "output": true,
  "apower": 31.2,
  "voltage": 234.8,
  "freq": 50.0,
  "current": 0.246,
  "aenergy": {"total": 118162.239},
  "temperature": {"tC": 39.4, "tF": 102.9}
}
```
 
### Example payload from Pro 3EM:
```json
{
  "id": 0,
  "a_current": 0.020,
  "a_voltage": 234.4,
  "a_act_power": 0.0,
  "a_aprt_power": 4.7,
  "a_pf": 0.00,
  "a_freq": 50.0,
  "b_current": 0.021,
  "b_voltage": 234.2
}
```
 
---
 
## Step 4 — Configure settings.json
 
This is the main configuration file that maps MQTT topics to OPC UA nodes.
 
### Important rules:
- `nodeid` must use string format `ns=2;s=SHORTNAME` — **never use `i=` with topic paths**
- The colon `:` in topic names like `switch:0` is invalid in OPC UA node names — use short aliases in `nodeid`
- `type` must be `"String"` for JSON payloads
### Complete settings.json for Kunststofflabor C127:
 
```json
{
  "mqtt": {
    "host": "192.168.0.210",
    "port": 1883
  },
  "opcua": {
    "endpoint": "opc.tcp://0.0.0.0:4840/freeopcua/server/"
  },
  "topics": [
    {
      "topic": "KA-C127_1PM-SW_101/status/switch:0",
      "nodeid": "ns=2;s=SW101",
      "type": "String"
    },
    {
      "topic": "KA-C127_1PM-SW_102/status/switch:0",
      "nodeid": "ns=2;s=SW102",
      "type": "String"
    },
    {
      "topic": "KA-C127_1PM-SW_103/status/switch:0",
      "nodeid": "ns=2;s=SW103",
      "type": "String"
    },
    {
      "topic": "KA-C127_1PM-SW_104/status/switch:0",
      "nodeid": "ns=2;s=SW104",
      "type": "String"
    },
    {
      "topic": "KA-C127_1PM-SW_105/status/switch:0",
      "nodeid": "ns=2;s=SW105",
      "type": "String"
    },
    {
      "topic": "KA-C127_1PM-SW_106/status/switch:0",
      "nodeid": "ns=2;s=SW106",
      "type": "String"
    },
    {
      "topic": "KA-C127_1PM-SW_107/status/switch:0",
      "nodeid": "ns=2;s=SW107",
      "type": "String"
    },
    {
      "topic": "KA-C127_1PM-SW_109/status/switch:0",
      "nodeid": "ns=2;s=SW109",
      "type": "String"
    },
    {
      "topic": "KA-C127_1PM-SW_111/status/switch:0",
      "nodeid": "ns=2;s=SW111",
      "type": "String"
    },
    {
      "topic": "KA-C127_1PM-SW_114/status/switch:0",
      "nodeid": "ns=2;s=SW114",
      "type": "String"
    },
    {
      "topic": "KA-C127_3EM_120/status/em:0",
      "nodeid": "ns=2;s=EM120",
      "type": "String"
    },
    {
      "topic": "KA-C127_3EM_121/status/em:0",
      "nodeid": "ns=2;s=EM121",
      "type": "String"
    },
    {
      "topic": "KA-C127_3EM_122/status/em:0",
      "nodeid": "ns=2;s=EM122",
      "type": "String"
    },
    {
      "topic": "KA-C127_3EM_128/status/em:0",
      "nodeid": "ns=2;s=EM128",
      "type": "String"
    },
    {
      "topic": "KA-C127_3EM_120/status/emdata:0",
      "nodeid": "ns=2;s=EMDATA120",
      "type": "String"
    },
    {
      "topic": "KA-C127_3EM_121/status/emdata:0",
      "nodeid": "ns=2;s=EMDATA121",
      "type": "String"
    },
    {
      "topic": "KA-C127_3EM_122/status/emdata:0",
      "nodeid": "ns=2;s=EMDATA122",
      "type": "String"
    },
    {
      "topic": "KA-C127_3EM_128/status/emdata:0",
      "nodeid": "ns=2;s=EMDATA128",
      "type": "String"
    },
    {
      "topic": "KA-C127_GW_150/status",
      "nodeid": "ns=2;s=GW150",
      "type": "String"
    },
    {
      "topic": "KA-C127_GW_151/status",
      "nodeid": "ns=2;s=GW151",
      "type": "String"
    }
  ]
}
```
 
> ⚠️ **Critical:** The `endpoint` must use `0.0.0.0` (not `localhost`) so that external OPC UA clients can connect. Using `localhost` restricts access to the Pi only.
 
---
 
## Step 5 — Fix the mqtt2opcua.py Script
 
The default script has a bug: it subscribes to modified topic names (with `_` replacing `:` and `/`) but the real MQTT topics contain these characters. This causes the bridge to never receive messages and values stay empty.
 
### Open the script
```bash
nano ~/Desktop/IoT-Basis-Schaltschrank/mqtt2opcua/mqtt2opcua.py
```
 
### Find this line (in `run_mqtt_client`):
```python
client.subscribe(t["topic"].replace(":","_").replace("/","_"))
```
 
### Change it to:
```python
client.subscribe(t["topic"])
```
 
### Also fix the variable name line (in `run_opcua_server`, around line 90):
```python
# WRONG - causes UaStringParsingError because : is invalid in OPC UA names
myvar = await myobj.add_variable(nodeid, t["topic"], vtype["default"], vtype["uatype"])
 
# CORRECT
myvar = await myobj.add_variable(nodeid, t["topic"].replace(":","_").replace("/","_"), vtype["default"], vtype["uatype"])
```
 
### Optionally change the server name (find this line):
```python
server.set_server_name("FreeOpcUa Python Server")
```
Change to:
```python
server.set_server_name("DHBW SmartFactoryLab Gateway-192.168.0.210")
```
 
---
 
## Step 6 — Create systemd Service (Auto-start)
 
Create a service so the bridge starts automatically on boot.
 
### Create the service file
```bash
sudo nano /etc/systemd/system/freeopc.service
```
 
### Paste this content:
```ini
[Unit]
Description=DHBW SmartFactoryLab MQTT to OPC UA Bridge
After=network.target mosquitto.service
 
[Service]
Type=simple
User=rpi
WorkingDirectory=/home/rpi/Desktop/IoT-Basis-Schaltschrank/mqtt2opcua
ExecStart=/usr/bin/python3 /home/rpi/Desktop/IoT-Basis-Schaltschrank/mqtt2opcua/mqtt2opcua.py settings.json
Restart=always
RestartSec=10
 
[Install]
WantedBy=multi-user.target
```
 
### Enable and start the service
```bash
sudo systemctl daemon-reload
sudo systemctl enable freeopc
sudo systemctl start freeopc
```
 
### Verify it's running
```bash
sudo systemctl status freeopc
```
 
Expected output:
```
● freeopc.service - DHBW SmartFactoryLab MQTT to OPC UA Bridge
     Loaded: loaded (/etc/systemd/system/freeopc.service; enabled)
     Active: active (running) since ...
```
 
### Useful service commands
```bash
sudo systemctl stop freeopc       # Stop the service
sudo systemctl restart freeopc    # Restart after config changes
sudo journalctl -u freeopc -f     # View live logs
```
 
---
 
## Step 7 — Connect UaExpert
 
1. Open **UaExpert** on the Windows PC
2. Go to **Server → Add Server**
3. Under **Custom Discovery**, double-click **"Double click to Add Server"**
4. Enter: `opc.tcp://192.168.0.210:4840/freeopcua/server/`
5. Select **Anonymous** authentication
6. Click **OK** → **Connect**
### Browsing data
- In the **Address Space** panel, expand: `Root → Objects → Object`
- All device nodes will appear (e.g. `KA-C127_1PM-SW_101_status_switch_0`)
- **Drag nodes** into the **Data Access View** panel to see live values
---
 
## Device Inventory (C127 Kunststofflabor)
 
### Plug S — KA-C127_1PM-SW_10x / 11x
 
| Device ID | Consumer |
|---|---|
| KA-C127_1PM-SW_101 | FTIR Spektrometer |
| KA-C127_1PM-SW_102 | Trockenschrank |
| KA-C127_1PM-SW_103 | PC1 |
| KA-C127_1PM-SW_104 | PC2 |
| KA-C127_1PM-SW_105 | Thermoformanlage EG |
| KA-C127_1PM-SW_106 | Kühler Doppelschnecke |
| KA-C127_1PM-SW_107 | DSC |
| KA-C127_1PM-SW_109 | Muffelofen |
| KA-C127_1PM-SW_111 | Kühler Wasserbad Extruder |
| KA-C127_1PM-SW_114 | Warmwasser Flur |
 
### Pro-3EM (3-phase, 400V, 16A CEE) — KA-C127_3EM_12x
 
| Device ID | Consumer |
|---|---|
| KA-C127_3EM_120 | Muffelofen + Trockenschrank |
| KA-C127_3EM_121 | Baby-Plast |
| KA-C127_3EM_122 | Rheometer |
| KA-C127_3EM_128 | Extruder 32A |
 
### BLU Gateways (Bluetooth → WiFi) — KA-C127_GW_15x
 
| Device ID | Connected Thermostats |
|---|---|
| KA-C127_GW_150 | BluTrv200, BluTrv201, BluTrv202, BluTrv203 + DW01–DW06 |
| KA-C127_GW_151 | BluTrv200, BluTrv201 + DW07–DW09 |
 
---
 
## Troubleshooting
 
### UaExpert shows "Bad Timeout" when connecting
→ Check that `settings.json` uses `0.0.0.0` not `localhost` in the endpoint.
→ Verify port 4840 is open: `sudo netstat -tlnp | grep 4840` — must show `0.0.0.0:4840`.
→ Test from Windows: `Test-NetConnection 192.168.0.210 -Port 4840` — must show `TcpTestSucceeded: True`.
 
### Values are empty in Data Access View
→ The subscribe line in `mqtt2opcua.py` was replacing `:` and `/` — fix as described in Step 5.
→ Check logs: `sudo journalctl -u freeopc -f`
 
### UaStringParsingError on startup
→ The topic string contains `:` which is invalid in OPC UA qualified names.
→ Fix: use `.replace(":","_").replace("/","_")` on the variable name parameter (not the nodeid).
 
### Service not starting
→ Check the `User=` in the service file matches your Pi username (`rpi` or `pi`).
→ Check the path in `WorkingDirectory=` and `ExecStart=` is correct.
 
---
 
## References
 
- mqtt2opcua bridge: https://github.com/k-satosi/mqtt2opcua
- OPC UA IIoT StarterKit: https://github.com/OPCFoundation/UA-IIoT-StarterKit
- Raspberry Pi setup docs: https://github.com/OPCFoundation/UA-IIoT-StarterKit/tree/master/docs/setup/raspberrypi
- OPC UA to MQTT guide: https://i-flow.io/en/ressources/opc-ua-to-mqtt-integration-step-by-step-guide/