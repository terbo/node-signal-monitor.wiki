# YAML Configuration files

Located in baseDir/etc, these files customize and fine-tune the operation of sigmon.

All configuraturable options for each program and module.

## Current top level objects:

*  baseDir - the full root directory location of the sigmon files, configs and data.
            until I figure out how to reliably find this, or define options for
            placing assets in user configurable locations.

*  devices - populated by devices.yaml

            this object holds lists of various devices to monitor.
            these lists accept wifi/bt mac addresses, ssids, and 24 bit sensor mac "ids"
            and perhaps regex in the future.

*  device  - notably confusing, this object holds default options for handling devices.
            sync time, session length, rssi limits, and also database prune selectors

*  db      - options for the file database, and soon the mongo server

*  ws      - options for the websocket server.

*  server  - configures the web socket server and message coordinator.

*  sensor  - options that all sensors use

*  gps     - configure either a gps server or define a static location.
            can be updated by each sensor via the command line.

*  wifi    - options for the wifi sensor and interface channel hopping.
            future: optional pcap file saving, and packet filter

*  rtlsdr  - options for the rtl_433 SDR sensor

*  console - defaults for the TUI, currently sound and soon speech

*  oui     - options for location and automatic updating of oui registry, which is recommended

*  logging - unused, future options for file logging

*note: all times are in milliseconds unless noted*

## Files

It would be nice if YAML configuration files were generated from markdown which included detailed descriptions and notes... like

### main.yaml

Description: This file contains general settings inherited by other configuration files, as well as site and install specific options.

#### version

Description: Version of the distribution and configuration file
Default: None
Type: Version Triplet

#### base

Description: The directory under which other directories are generally structured.
Default: ./
Type: Directory

#### sitename

Description: Optional site-specific name as used in ```zones.yaml```
Default: None
Type: String


