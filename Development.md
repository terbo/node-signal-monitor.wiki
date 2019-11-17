# Development

Current list of [changes available here](Changes)

[Configuration](Configuration) is detailed here.

# Design Considerations

*Did you know that modern computer software design philosophy descended from design principles established in the 1950's through architectural design research
?*

#### _TODO_: Document Old Sigmon Design

## Software roles:

### Sensor

 * Bluetooth
 * Wifi
 * SDR
 * LocalDB

### Server

 * 1-Way:
 * * Packet Processor
 * 2-Way:
 * * Device Tagger
 * N-Way:
 * * Device Storage
 * * Message Coordinator
 * * Log Coordinator
 * * Notifications/Alerts?

### Libraries

 * wifi:
 * * channel/packet types
 * * channel hopper

 * device:
 * * session container
 * * tag container
 * * statistics and graphs
 * * location container
 * * localization functions
 * * groups and management

 * gps interface
 * logger
 * date and time processing / syncronization
 * sensor container

## Configuration

## Modules

## Sessions
*OLD* Method
Determining return devices and how long they have been visible is pretty simple right now:

When devices are first detected a session is created whose entry and exit are the detection time.
Each new detection before the variable session length extends that exit time.
A Sessions length is configuratble, with the default being 4 minutes.

If a device leaves (or is not detected) for 10 minutes, then returns, it is tagged as a repeat
device. If it previously was seen for a sessions length, it is then tagged session.

### Problem
It's hard to verify the legitimacy of this scheme.

In previous code, something fairly functional, but very complex was used.
The result was something like probr.ch achieved, so it was kept, but now
I am imagining how to test this.

**TODO**

A simple probe generator configured with a mac and times to transmit can verify if this
scheme works.

### Ideal

I wake up at 7am, check phone, first session [phone was randomly probing all night though?]

leave at 8:30, session should be 1h30m

Return at 4pm, game until 10pm, turn off devices: session should be  6hr


So obviously I don't want to be shown as having had a session all night,
NOR not being present.

I should be marked as gone from 8:30 to 13:30

Return at 4.

## Websocket Message Format
*OLD* Format

Until I have time to investigate a module that does this..

The web socket server and client are designed to send JSON
messages back and forth in this format:

either msg.type or msg.cmd are required.

```json
message = {
  type: client: [ data | log | status | time ]
  type: server: [ dump | latest | status | location | time ]

  cmd: dump | latest | status | stream | subscribe | unsubscribe
  args: [command arguments]
  data: [payload]
}
```

## Data Storage / Proxying
*OLD* Format
This will replaced by NeDB soon, which will
follow a schema similar to what sigmon uses.


```json
data = {
  type: null, // ap, sta
  mac: str,
  macSm: str, // abbreviated mac
  seen: { first: date, last: date },
  vendor: str,
  vendorSm: str, // abbreviated vendor
  ssid: pkt.ssid,
  rssi: { last: int, max: int, min: int, avg: int},
  location: { lon: long, lat: long },
  hosts: {}, // clients / ssids
  packets: [], // beacons / probes
  totalPackets: int,
  totalBytes: int,
}
```

## Logging
*OLD* Method
Currently pm2 records stdout logging from each application.

PM2 can be configured to move the log files, which can be
used to place them inside of the sigmon directory.

The desire is to have all logs streamed back to the server and
have that directed into a WS stream.


## Fingerprinting
<Fingerprinting in Kismet> is done partially from hashing IE tags. Interesting.

## User Interfaces

Though the <CLI UI> is fairly monolithic, there are other options for viewing collected data, such as ...

## Device Lists

## Zones

Modeled after [Home Assistant zones](https://www.home-assistant.io/integrations/zone/)

## Wigle

From <https://wigle.net/phpbb/viewtopic.php?t=2406>:

```text

there are a number of public formats that you can use to upload to WiGLE. Many of them (Kismet in particular) are quite well documented. If you decide to use the WiGLE format, it's unofficial outside of the client, but the headers of the WiGLE format CSV format consist of two rows. the first is a device description header, which is specific to android devices:

WigleWifi-<version>,appRelease=<version name>,model=<android model>,release=<android build>,device=<android device>,display=<android display>,board=<android board>,brand=<android brand>

this is followed by a data header for the CSV format:

MAC,SSID,AuthMode,FirstSeen,Channel,RSSI,CurrentLatitude,CurrentLongitude,AltitudeMeters,AccuracyMeters,Type

the data follows. Not a perfect spec, but we show how the data is written at: this spot in github. If you decide to implement against the WiGLE CSV, I recommend capturing the version of WiGLE Wifi Wardriving you implement against, in case we need to make modifications to future versions!
```

## npmjs.org Libraries


