# ha-cbus2mqtt-polling Installation Guide

A modified version of the cbus2mqtt Home Assistant add-on with **state polling support** to keep Home Assistant in sync with C-Bus light states.

## Repository URL

```
https://github.com/haroldjcarp/ha-cbus2mqtt-polling
```

## Installation Steps

### 1. Add the Repository to Home Assistant

1. In Home Assistant, go to **Settings** → **Add-ons** → **Add-on Store**
2. Click the **⋮** (three dots menu) in the top right corner
3. Select **Repositories**
4. Paste the repository URL:
   ```
   https://github.com/haroldjcarp/ha-cbus2mqtt-polling
   ```
5. Click **Add**
6. Close the dialog

### 2. Install the Add-on

1. Refresh the Add-on Store page
2. Scroll down to find **cbus2mqtt** in the list
3. Click on it and then click **Install**
4. Wait for the installation to complete

### 3. Configure the Add-on

Go to the **Configuration** tab and set the following options:

#### Required Settings

| Option | Description | Example |
|--------|-------------|---------|
| `mqtt_broker_address` | MQTT broker address | `core-mosquitto` |
| `mqtt_user` | MQTT username | `your_user` |
| `mqtt_password` | MQTT password | `your_password` |
| `tcp_or_serial` | Connection type | `Use a IP connection to CBUS` |
| `cbus_connection_string` | C-Bus CNI/PCI address | `192.168.0.50:10001` |

#### State Polling Settings (New)

| Option | Default | Description |
|--------|---------|-------------|
| `poll_on_startup` | `true` | Poll all groups when the add-on starts |
| `poll_interval_seconds` | `300` | How often to poll (in seconds). Set to `0` to disable periodic polling |
| `poll_group_start` | `0` | First group address to poll |
| `poll_group_end` | `255` | Last group address to poll |

#### Recommended Polling Configuration

For most installations:
- `poll_on_startup`: `true`
- `poll_interval_seconds`: `300` (5 minutes)
- `poll_group_start`: `0` (or your first used group)
- `poll_group_end`: `50` (or your last used group)

### 4. Start the Add-on

1. Go to the **Info** tab
2. Click **Start**
3. Check the **Log** tab to verify it's working

## Verifying Polling is Working

1. Set `log_verbosity` to `DEBUG` in the configuration
2. Restart the add-on
3. Check the logs for messages like:
   ```
   Polling C-Bus states for groups 0-255
   Sending status request for block 0
   Poll: Group 5 level = 128
   Completed polling all states
   ```

## Troubleshooting

### Lights not updating in Home Assistant

1. Verify your MQTT broker is running
2. Check the add-on logs for errors
3. Ensure your C-Bus CNI IP and port are correct
4. Try increasing `log_verbosity` to `DEBUG`

### Polling not triggering

1. Verify `poll_on_startup` is `true` or `poll_interval_seconds` is greater than 0
2. Check the logs for "Polling C-Bus states" messages
3. Restart the add-on

### Connection refused errors

1. Verify your C-Bus CNI is accessible from Home Assistant
2. Check that no other application is connected to the CNI (it only allows one connection)

## What This Modification Does

The original cbus2mqtt add-on only updates Home Assistant when it receives **events** from the C-Bus network. If an event is missed (network glitch, restart timing, etc.), Home Assistant's state becomes out of sync.

This modified version adds **state polling** which:
1. Sends C-Bus status request commands to query actual light levels
2. Processes the responses and updates MQTT/Home Assistant
3. Runs on startup and periodically to keep states synchronized

## Credits

- Original cbus2mqtt add-on: [MtSamsonite/ha-cbus2mqtt](https://github.com/MtSamsonite/ha-cbus2mqtt)
- Underlying cmqttd/libcbus: [micolous/cbus](https://github.com/micolous/cbus)
- State polling modifications: Added to address state sync issues
