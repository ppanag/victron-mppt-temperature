# Victron MPPT internal temperature (Venus OS Node-RED)

Reads the internal temperature of up to four Victron SmartSolar chargers connected to a Venus OS device, shows it on a dashboard chart, and controls cooling fans from it.

## Files

| File | Contents |
|---|---|
| `flow.json` | read the temperatures and chart them |
| `fan-control.json` | optional: fan control and high-temperature charger shutdown |

## Reading the temperatures

1. Every 300 s, one exec node per charger (`ttyUSB0` to `ttyUSB3`) reads register `0xEDDB` and the charger serial number:

       dbus -y com.victronenergy.solarcharger.ttyUSB0 /Devices/0/VregLink GetVreg %0xEDDB && dbus -y com.victronenergy.solarcharger.ttyUSB0 /Serial GetValue

2. The `format` function decodes the two data bytes (signed, little-endian, 0.01 °C).
3. The result goes to the dashboard chart, one line per charger serial number.

Import `flow.json` in Node-RED and set the `ttyUSB*` names in the exec nodes to match your chargers. It needs `node-red-dashboard`.

## Fan control (optional)

Skip this if you only want the temperatures.

`temp relay control` acts on the highest temperature:

| Temperature | Action |
|---|---|
| above 42 °C | fans on (Venus relay 2 and a command to an Arduino) |
| below 38 °C | fans off |
| above 62 °C | switch chargers off |

To enable it:

1. Import `fan-control.json` into the same tab. It needs the Victron nodes.
2. Before deploying, set:
   - the two charger-off nodes (only two chargers are switched off, `solarcharger/289` and `/290`)
   - the serial port `/dev/arduino`
   - the `to email node` link, which is left unconnected here
3. Connect the output of `format` to the input of the unnamed `join` node.
4. Optionally, connect the `range` node to the chart to plot the fan state.
