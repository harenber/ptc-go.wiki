# PACTOR connections with Pat on Android

This Wiki page explains how to make HF Winlink connections on Android devices using the [SCS PACTOR](https://p4dragon.com/) modems (Packet radio should work as well). I assume you are familiar with setting up Pat.

There are two ways to do this, matching the two PACTOR engines in Pat (see the [Home](Home) page):

* **`ptb` engine (recommended):** the [PACTOR-TCP-Bridge (ptb)](https://git.dl1thm.de/harenber/ptb/) runs inside Termux and connects **directly** to the TCP port of the Bluetooth/TCP bridge app. You do not need `socat`, and you get listen mode and GPS.
* **`serial` engine (legacy):** Pat opens the modem itself. As Pat expects a serial device, the TCP port has to be turned into a pseudo terminal with `socat`.

## Initial setup

### Hardware
1. A PACTOR modem with Bluetooth support. USB may work as well, but it works differently and I haven't tested it at all! I tested this with my [DR-7800](https://p4dragon.com/modems.html).
2. A reasonably recent Android device (I tested it on a Samsung Galaxy Tab 4).

### Software on your Android device
1. [Termux](https://termux.dev/), which can easily be installed from the [F-Droid app store](https://f-droid.org/en/packages/com.termux/).
2. An Android Bluetooth/TCP bridge app. There seem to be none on F-Droid, but I have successfully tested both of the following apps by Marek Masár, which are available on Google Play (one is the free version; I bought the "Pro" one):
  * (free version) ["Bluetooth Bridge (+TCP)"](https://play.google.com/store/apps/details?id=masar.bb)
  * (paid "Pro" version) ["BT/USB/TCP Bridge Pro"](https://play.google.com/store/apps/details?id=masar.bluetoothbridge.pro)
3. Pat compiled for Android. I will provide a detailed guide in the future.

### Packages inside Termux
* For the `ptb` engine: `git` and `golang`, to build ptb: `pkg install git golang`
* For the `serial` engine: `socat`: `pkg install socat`

## Connecting the modem to the Android ecosystem

Termux currently has no Bluetooth support (although there is some [work in progress](https://github.com/StevenSalazarM/Termux-api-bluetooth)), so we use a bridge app that makes the modem reachable over TCP. This takes two steps:

1. **Connect the modem to your Android device.** The PACTOR modem is a normal serial Bluetooth device. How to set up Bluetooth on your modem is described in the [DR-7X00 installation guide](https://www.p4dragon.com/download/InstallationGuide_DR-7X00.pdf). Once you have set it up, you should be able to pair your modem with your Android device.
2. **Set up the Bluetooth/TCP bridge.** Start one of the apps mentioned above. It shows a three-part screen: two "endpoints" at the top and some statistics below. We are interested in the endpoints. On one side, select `Connect to classic Bluetooth device` and, on the next screen, select your PACTOR modem. On the other side, select `Start TCP server`. On the next screen, change the port to a number above 1024. I used 8899 here; we will need this number later.

[[images/IMG_20211227_210405_188.jpg]] [[images/IMG_20211227_210353_158.jpg]] [[images/IMG_20211227_210338_233.jpg]]

## Option 1: ptb (recommended)

ptb can connect to the modem over TCP itself, so it can talk to the bridge app directly.

Build ptb inside Termux:

```
git clone https://git.dl1thm.de/harenber/ptb/
cd ptb
go build
```

Start `./ptb` once. It creates a default configuration file and tells you where it is. Edit it and set `device` to the TCP port of the bridge app (replace 8899 with the port you have chosen above):

```yaml
device: tcp://127.0.0.1:8899
baudrate: 115200
mycall: N0CALL
server_address: 127.0.0.1:8300
data_address: 127.0.0.1:8301
gpsd_address: ""
cmdline_init: ""
vara_mode: false
```

The baud rate between ptb and the bridge app does not really matter over TCP; the bridge app takes care of the Bluetooth link. As on other systems, the port of `data_address` must be the port of `server_address` plus one, and `vara_mode` must be `false`.

Start ptb again and wait until it has initialized the modem. Then configure Pat:

```json
"pactor": {
  "engine": "ptb",
  "rig": ""
},
"pactor_ptb": {
  "addr": "localhost:8300"
},
```

Tip: run ptb in its own Termux session (swipe in from the left edge and tap "New session"), or start it in daemon mode with `./ptb -d &`, and run Pat in another one.

### GPS on Android

If a GNSS receiver is connected to your modem, set `gpsd_address: 127.0.0.1:2947` in the ptb configuration and `"addr": "localhost:2947"` in Pat's `gpsd` section. Your position is then available to Pat, for example for position reports and forms. See the [Home](Home) page for details.

### Rig control on Android

Rig control through the modem has not been tested on Android. ptb creates its pseudo terminal at `/tmp/my_virtual_serial`, and `/tmp` is not writable for normal apps on Android, so it will most likely not work in Termux at the moment.

## Option 2: the serial engine with socat (legacy)

Inside Termux, start the following command (replace the port number with the one you have chosen above):

```
socat pty,link=ttyBT tcp:127.0.0.1:8899 &
```

This creates a pseudo terminal named `ttyBT` in the current directory. This is our modem device inside Termux. The relevant part of your Pat `config.json` looks like this (add `custom_init_script` if needed):

```json
"pactor": {
  "engine": "serial",
  "path": "/data/data/com.termux/files/home/ttyBT",
  "baudrate": 115200,
  "rig": "",
  "custom_init_script": ""
},
```

## Done

Congrats! You can now use Pat just like on other devices, and send and receive HF e-mails from your Android device :-).
