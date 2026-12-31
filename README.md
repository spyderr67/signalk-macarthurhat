# signalk-macarthurhat

Sets up the [MacArthur HAT](https://macarthur-hat-documentation.readthedocs.io/) v1.2 for Signal K without OpenPlotter.

This is an English version of [Noetskal/signalk-macarthurhat](https://github.com/Noetskal/signalk-macarthurhat), with support for HaLOS and a few fixes.

You choose which ports of the HAT you use, and the script sets up only those.

- **Raspberry Pi:** 4 or 5
- **Signal K:** through the [Universal Installer](https://github.com/dirkwa/signalk-universal-installer), on [HaLOS](https://github.com/halos-org/halos), or installed directly on the Pi

So far the script has only been tested with simulated devices, not on a real Pi.

## Setup

Run this on the Pi as a normal user, not with `sudo`:

    bash <(curl -fsSL https://raw.githubusercontent.com/spyderr67/signalk-macarthurhat/main/macarthur-setup.sh)

The script asks a few questions and then sets everything up. The arrow keys move the selection, the space bar ticks an item, and Enter confirms.

1. **Set up:** Select the ports, create a Wi-Fi hotspot if you want one, and confirm the change to the boot configuration. A backup copy is made first. This also works with no devices connected. The Pi then restarts.
2. **Check:** Log in again and enter `macarthur-hat`. The script creates this command during setup, and it works without internet. It looks for the connected devices and creates any missing connections in Signal K. The devices need to have power for this.

| Command | Effect |
|---|---|
| `macarthur-hat setup` | change the selected ports |
| `macarthur-hat check` | test and connect to Signal K |
| `macarthur-hat hotspot` | set up the Wi-Fi hotspot, turn it on and off |
| `macarthur-hat hotspot change` | change the name, password or Ethernet port |
| `macarthur-hat hotspot delete` | delete the hotspot |
| `macarthur-hat remove` | undo everything |

The original German commands (`einrichten`, `pruefen`, `hotspot aendern`, `hotspot loeschen`, `entfernen`) still work.

After `remove`, groups, installed packages, `cmdline.txt` and the connections in Signal K stay as they are. To update, run the first command again with `setup` at the end.

## Wi-Fi hotspot

The Pi can provide its own Wi-Fi network while staying connected to another one. Devices on the hotspot share its internet connection.

- Signal K on the hotspot: `http://10.42.0.1:3000`
- SSH on the hotspot: `ssh <user>@10.42.0.1`

The built-in Wi-Fi chip can only do both on the same channel. The `macarthur-hotspot` service creates a second adapter, `ap0`, for this and always sets the hotspot to the channel of the other Wi-Fi network. This means:

- If the other Wi-Fi network changes channel, the hotspot restarts briefly.
- If the other Wi-Fi network is in the 5 GHz band, the hotspot runs there too. The Pi is not allowed to run a hotspot on channels 52 to 144. To fix this, set the router to a channel from 36 to 48, or to 2.4 GHz.
- Both networks share the available speed.
- There are [reports](https://github.com/raspberrypi/bookworm-feedback/issues/220) that the Pi 5 loses the other Wi-Fi network after hours or days in this mode. A second Wi-Fi adapter on a USB port is more reliable. If there are several adapters, the script asks which one should run the hotspot.

### Including the Ethernet port in the hotspot

If you want, the Pi's Ethernet port can be part of the hotspot too. Wired devices, connected directly or through a switch, are then on the same network as the Wi-Fi devices and get their address from the Pi.

- The Pi waits about a minute after a cable is plugged in. If it finds a router on the cable during that time, the port stays out of the hotspot and the Pi uses the router's internet as usual.
- If a router is always connected to the cable, answer No to this question. If the router starts more slowly than the Pi, the Pi does not detect it in time and hands out wrong addresses on its network.
- When the hotspot is off, the port works normally again.

The hotspot requires NetworkManager, which means Raspberry Pi OS Bookworm or later.

## What gets set up

| No. | Function | Pins | Pi 5 | Pi 4 |
|---|---|---|---|---|
| 1 | AIS (MAIANA) | GPIO14, GPIO15 | `/dev/ttyAMA0` | `/dev/ttyAMA0` |
| 2 | NMEA 0183, port 1 | GPIO4, GPIO5 | `/dev/ttyAMA2` | `/dev/ttyAMA3` |
| 2 | NMEA 0183, port 2 | GPIO12, GPIO13 | `/dev/ttyAMA4` | `/dev/ttyAMA5` |
| 3 | NMEA 2000, 250 kbit/s | SPI0 CE1, GPIO25 | `can0` | `can0` |
| 4 | 1-Wire | GPIO19 | `/sys/bus/w1/devices` | `/sys/bus/w1/devices` |
| 5 | I2C sensors | GPIO2, GPIO3 | `/dev/i2c-1` | `/dev/i2c-1` |
| 6 | Seatalk1, receive only | GPIO20 | UDP port 10141 | UDP port 10141 |
| 7 | On/off switch | GPIO21, GPIO26 | `macarthur-schalter` service | `macarthur-schalter` service |

On the Pi 4, number 1 turns off the built-in Bluetooth because it needs the same interface.

### HaLOS

The script detects HaLOS by itself. The Signal K container there already has access to the Pi's devices and network. Because Signal K requires a login on HaLOS, `check` shows the details of any missing connections, and you create them yourself under Data Connections.

### Signal K without the Universal Installer

If the script finds neither the Universal Installer's container nor HaLOS, it only sets up the interfaces on the Pi. That is enough if Signal K runs directly on the Pi. In that case, run the script as the user that Signal K runs under. If Signal K runs in a different container, you need to pass the listed devices through yourself.

If Signal K has a login set up, `check` cannot create the connections itself and shows the required details instead. If Signal K uses a port other than 3000, put `SIGNALK_PORT=…` in front of the command.

### On/off switch

This only makes sense if the HAT's 12 V power module powers the Pi. When 12V SW is switched off, the Pi shuts down after about three seconds, and the HAT then cuts its power. When 12V SW is switched on, the Pi starts again.

The switch is only monitored once 12 V has been present on 12V SW since startup, so the Pi stays on when it runs from a USB power supply on your desk. Do not connect the power supply and the power module at the same time.

Run `check` before using the switch for the first time. It checks that the power module stays on until shutdown is complete.

### Seatalk1

A service on the Pi (`macarthur-seatalk`) reads the data and sends it to Signal K as `$STALK` sentences. `check` creates the matching connection there. Signal K's own Seatalk connection does not work in the Universal Installer's container because the Python library `gpiod` is missing. The service needs `python3-libgpiod` version 2 or later.

## Suitable plugins

- MAIANA: [signalk-maiana](https://github.com/Noetskal/signalk-maiana)
- BME680 and MPU-9250/6500: [signalk-i2c](https://github.com/Noetskal/signalk-i2c)
- 1-Wire: [signalk-1wire-temperature](https://github.com/johansolve/signalk-1wire-temperature)

License: MIT
