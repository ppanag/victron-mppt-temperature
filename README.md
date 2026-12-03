# Victron MPPT internal temperature (Venus OS Node-RED)

Reads the internal temperature of up to four Victron SmartSolar chargers connected to a Venus OS device, shows it on a dashboard chart, and controls cooling fans from it.

## How it works

1. Every 300 s, one exec node per charger (`ttyUSB0` to `ttyUSB3`) reads register `0xEDDB` and the charger serial number:

       dbus -y com.victronenergy.solarcharger.ttyUSB0 /Devices/0/VregLink GetVreg %0xEDDB && dbus -y com.victronenergy.solarcharger.ttyUSB0 /Serial GetValue

2. The `format` function decodes the two data bytes (little-endian, 0.01 °C).
3. `temp relay control` acts on the highest temperature:

| Temperature | Action |
|---|---|
| above 42 °C | fans on (Venus relay 2 and a command to an Arduino) |
| below 38 °C | fans off |
| above 62 °C | switch chargers off |

## Use

Import `flow.json` in Node-RED. It needs the Victron nodes and `node-red-dashboard`.

Adapt before use:

- the `ttyUSB*` names in the exec nodes
- the two charger-off nodes (only two chargers are switched off, `solarcharger/289` and `/290`)
- the serial port `/dev/arduino`
- the `to email node` link, which is left unconnected here

## Known limitation

The value is decoded as unsigned. If the register is signed, as I believe, temperatures below 0 °C read as about 655 °C and would trigger the shutdown.
