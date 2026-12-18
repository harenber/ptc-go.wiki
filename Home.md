# Using SCS PACTOR modems with Pat

(If you came here through the Pat Wiki, please read the full text!)

## What is this?

This Wiki explains how to use the PACTOR modems manufactured by [SCS](https://scs-ptc.com)
(PTC-II, PTC-III, the P4dragon DR-7X00 series and compatible models) with the
[Pat Winlink client](https://getpat.io/). The code talks to the modems using the
WA8DED hostmode, which gives full binary transparency.

Pat supports two ways ("engines") to talk to a PACTOR modem:

| | `ptb` engine (**recommended**) | `serial` engine (legacy) |
|---|---|---|
| How it works | Pat connects over TCP to the separate program [PACTOR-TCP-Bridge (ptb)](https://git.dl1thm.de/harenber/ptb/), which owns the modem | Pat opens the serial port itself, using the driver in this repository (ptc-go) |
| Available in | Pat versions after v1.1.0 | Pat v0.7.0 and later |
| Outgoing connections | yes | yes |
| Listen mode (incoming P2P connections) | **yes** | no |
| GPS position from a GNSS receiver attached to the modem | **yes** | no |
| Rig control (hamlib) through the modem's TRX port | **yes** | no |
| Modem stays in hostmode between connections | yes | no, it is re-initialized for every connection |
| Extra init commands per connection (`?init=...`) | no (use `cmdline_init` in ptb) | yes |

The `ptb` engine follows the same pattern Pat uses for other HF modes such as VARA:
a separate program controls the modem, and Pat connects to it over a pair of TCP
sockets (one for commands, one for data). Keeping the modem permanently in
hostmode is what makes listen mode possible, and it lets the bridge use the
modem's other WA8DED channels for GPS data and transceiver control at the same time.

The `serial` engine is the original driver. It is still included in Pat and
remains the default for backwards compatibility, so existing configurations keep
working. New installations should use the `ptb` engine.

The code in this repository is developed independently from Pat itself,
although in close collaboration. Please do not bother Martin, LA5NTA, with
questions about the PACTOR support. Instead, see [Seeking help](#seeking-help) below.

Author: Torsten Harenberg, DL1THM (initial version), with large contributions
and bug fixes in the `serial` engine from @blockmurder. 

## Option 1: the PACTOR-TCP-Bridge (`ptb` engine, recommended)

### Overview

```
PTC modem  <--USB/serial/Bluetooth-->  ptb  <--TCP (command + data)-->  Pat
                                        |
                                        +--> gpsd-compatible TCP socket  (optional, GPS)
                                        +--> pseudo tty for rigctld      (optional, rig control)
```

### Step 1: install and configure ptb

Get the PACTOR-TCP-Bridge from <https://git.dl1thm.de/harenber/ptb/> and build it
with `go build`. The [ptb README](https://git.dl1thm.de/harenber/ptb/) describes
all its options in detail. In short:

When you start `ptb` for the first time, it creates a default configuration file
and tells you where it is. Edit it, for example:

```yaml
device: /dev/ttyUSB0
baudrate: 57600
mycall: N0CALL
server_address: 127.0.0.1:8300
data_address: 127.0.0.1:8301
gpsd_address: ""
cmdline_init: ""
vara_mode: false
```

Important:

* The port of `data_address` **must** be the port of `server_address` plus one
  (8300 → 8301). Pat derives the data port this way.
* `vara_mode` **must** be `false`. Pat's `ptb` engine talks to the bridge natively.
* For the baud rate of P4dragon modems, see [Supported hardware](#supported-hardware).

Start `ptb` and wait until it has finished initializing the modem.

### Step 2: configure Pat

Run `pat configure` (or use the configuration page of the web GUI, which has an
*Engine* selector in the PACTOR section) and set:

```json
"pactor": {
  "engine": "ptb",
  "rig": ""
},
"pactor_ptb": {
  "addr": "localhost:8300"
},
```

`addr` is the `server_address` (command socket) of ptb. If ptb runs on another
machine, use that machine's address here and make ptb listen on an address that
is reachable from Pat (for example `0.0.0.0:8300`).

The other keys of the `pactor` section (`path`, `baudrate`, `custom_init_script`)
are only used by the `serial` engine and are ignored by the `ptb` engine.

### Step 3: connect

To connect to the remote station PJ2A:

```
pat connect pactor:///PJ2A
```

`pactor://` uses the engine configured in `config.json`. You can also pick the
engine explicitly, using `pactor+ptb:///PJ2A` or `pactor+serial:///PJ2A`.

### Listen mode

With the `ptb` engine, Pat can accept incoming PACTOR connections (for example
P2P connections from other Winlink stations):

```
pat --listen pactor http
```

or tick *Listen for inbound P2P traffic* in the PACTOR section of the web GUI
configuration.

### GPS

If a NMEA-compatible GNSS receiver is connected to your PTC modem, ptb can
forward the position to Pat. ptb contains a small gpsd-compatible server, so you
do not need to run gpsd. Add a line like this to ptb's configuration:

```yaml
gpsd_address: 0.0.0.0:2947
```

and point Pat's `gpsd` section at it:

```json
"gpsd": {
  "enable_http": true,
  "allow_forms": true,
  "use_server_time": false,
  "addr": "localhost:2947"
},
```

See the ptb README for the NMEA pass-through mode, which is useful if you want
to run a real gpsd.

### Rig control through the modem

If your transceiver's CAT interface is connected to the TRX port of the PTC
modem, ptb makes it available on the local machine as a pseudo terminal at
`/tmp/my_virtual_serial` (Linux and macOS). Make sure the TRX port of the modem is
set up for your transceiver as described in the SCS manual. Then run hamlib's
`rigctld` on that pseudo terminal, for example:

```
rigctld -m <your hamlib rig model> -r /tmp/my_virtual_serial
```

and reference it in Pat:

```json
"hamlib_rigs": {
  "ptc-trx": {"address": "localhost:4532", "network": "tcp"}
},
"pactor": {
  "engine": "ptb",
  "rig": "ptc-trx"
},
```

Of course you can also use a rig whose CAT interface is connected directly to
your computer, just like with any other transport in Pat.

### Using Packet radio

ptb uses WA8DED channel 4 for PACTOR. Packet radio through the bridge has not been
tested yet.

## Option 2: the built-in serial driver (`serial` engine, legacy)

### Setup

The driver is included in the standard distribution of [Pat](https://getpat.io)
since v0.7.0.

Once you have successfully installed Pat,
[configure it](https://github.com/la5nta/pat/wiki/The-command-line-interface#configure).
Use `pat configure` to add an entry like this to your `config.json` file:

```json
"pactor": {
  "engine": "serial",
  "path": "/dev/ttyUSB0",
  "baudrate": 57600,
  "rig": "",
  "custom_init_script": "/home/pi/ptcinit.txt"
},
```

`engine` can be omitted, as `serial` is the default.

`path` is the TTY of your SCS modem. The example here is from Linux.

The `custom_init_script` parameter is completely optional. The file may contain
commands which are sent to the modem before it is switched to WA8DED mode. It is
generally not needed! Examples of useful commands are setting the audio level, or
any command needed to select the right frequency if you control your radio through
the modem. Please check the modem's manual for details. You **do not** need to
set basic parameters like your callsign with this feature; this is handled by the
code.

### Connect

To connect to the remote station PJ2A using the defaults set in your `config.json` file:

```
pat connect pactor:///PJ2A
```

*Deprecated*: to override the defaults from `config.json`, you may use the
following additional parameters:

```
pat connect "pactor:///PJ2A?host=/dev/ttyUSB0&baud=57600"
```

In addition to `custom_init_script`, you can send additional commands to the PTC
from the command line with the `init` parameter (new in v2.1). For example:

```
pat connect "pactor:///PJ2A?init=PTCH%2031"
```

I highly recommend putting the URL in quotation marks to prevent the shell from
interpreting any characters. Remember: these commands are sent to your PTC.
Depending on what they do, they may also change the behaviour of your modem in
future connections. Refer to the SCS manual for details.

A successful connection looks like this:

```
pi@pi2 ~/gopackages/src/github.com/la5nta/pat $ ./pat connect pactor:///PJ2A
2018/04/22 13:16:21 Connecting to PJ2A (pactor)...
2018/04/22 13:16:23 Connected to PJ2A ()
PJ2A - Linux RMS Gateway 2.4.0 Oct 24 2017 (FK52nd)

Welcome to the PJ2A Winlink 2000 RMS Gateway. VERONA Radio Club, Curacao, Dutch Caribbean

INFO: Host Name sandiego.winlink.org, Port 8772
Connected
[WL2K-5.0-B2FWIHJM$]
;PQ: ABCDEFGH
CMS via PJ2A >
>FF
;PM: DL1THM P7TVSXXASKRJ 987 SERVICE@winlink.org //WL2K User Notice
FC EM P7TVSXXASKRJ 1873 987 0
F> DE
1 proposal(s) received
Accepting P7TVSXXASKRJ
Receiving [//WL2K User Notice] [offset 0]
//WL2K User Notice: 100%
>FF
FQ
```

### Using Packet radio

(for advanced users only)

You can make the PTC use Packet radio instead of PACTOR by moving the PACTOR
channel away from the default channel 31 (a channel is a data stream inside the
WA8DED protocol). The easiest way to do that is to add an `init` option to the
connect command, for example:

```
pat connect "pactor:///PJ2A?init=PTCH%204"
```

### Limitations

The `serial` engine cannot accept incoming connections (no listen mode), and it
offers neither GPS nor rig control through the modem. Use the [`ptb` engine](#option-1-the-pactor-tcp-bridge-ptb-engine-recommended)
if you need any of these.

## Supported hardware

The code has been tested with the PTC-II, PTC-III and DR-7X00 series of SCS PTC
modems. It should work with USB, serial and Bluetooth connections.

The P4dragon series uses a non-standard baud rate of 829440 baud on Linux, for example:

```json
"pactor": {
  "path": "/dev/ttyUSB0",
  "baudrate": 829440,
  "rig": ""
},
```

(with ptb, set `baudrate: 829440` in its configuration file instead).

On operating systems other than Linux (macOS and Windows), you need to install
the SCS driver and follow its instructions about the baud rate to use. Bluetooth
connections on Linux do not need this non-standard baud rate either.

Support for the Dragon modems was tracked in [issue #3](https://github.com/harenber/ptc-go/issues/3).
Swiss PTC modems should be supported as well, see [issue #26](https://github.com/harenber/ptc-go/issues/26).

## Android

See [PACTOR connections with Pat on Android](Android). ptb can also connect to the
modem over TCP (`device: tcp://address:port`), which is handy together with a
Bluetooth-to-TCP bridge app on Android.

## Debugging

* `serial` engine: setting the environment variable `PACTOR_DEBUG` enables more
  debug messages. You can set the verbosity level from 1 (little debug output) to
  3 (a LOT of debug output), e.g. `PACTOR_DEBUG=2 pat connect pactor:///PJ2A`.
* `ptb` engine: setting `PAT_DEBUG=1` makes Pat log the commands it exchanges with
  ptb. ptb itself writes a log file (by default `ptb.log` in your temp directory,
  see `ptb --help`), and its terminal UI shows the traffic to and from the modem.

## Seeking help

The best place to ask for help is the
[Pat Google Group](https://groups.google.com/forum/#!forum/pat-users).

That is true even for questions about the PACTOR support: I (DL1THM) monitor the
Pat Google Group as well and will answer there.

Otherwise, feel free to open an issue in this repository if you find a bug that
has not been reported yet.

## Contributing

Contributions are very welcome. Please comment on the appropriate issues. Tests
on non-Linux systems are especially appreciated.

## Acknowledgments

First, I wish to thank Martin Hebnes Pedersen, LA5NTA, for developing Pat, for his
patience and for his helpful code reviews. Further thanks go to my good friend
Brett Ruiz, PJ2BR, for providing a second station for beta testing, and to
@blockmurder for testing and patches. Furthermore, I would like to thank the nice
folks at SCS for their support.
