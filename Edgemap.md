# Welcome to the rpi-edgemap wiki!

Edgemap image for RPi4 is 'firmware' rather than 'distro'. 

EdgeMap is simple browser based map UI designed for simplicity and resilience. It's main purpose is to allow peoples and organizations to integrate sensory sources to map display without complex and often externally hosted dependencies.

EdgeMap can be implemented to various embedded devices. I've created small footprint Linux firmware for Raspberry Pi 4 with very low runtime memory requirements ( < 500 MB RAM) and small firmware image size (~550 MB).

Image can be extracted to MicroSD card and separate read only partition can hold mbtiles maps, making system totally off the grid capable.

## Features

Bellow are summarized some targeted features. Most of these are present and implemented as proof of concept but require further work to be really useful. Please note also that I am not 'web developer' and it might show.

## Operational flexibility

* Requires no Internet connection (for complete off the grid use)
* Uses offline mbtile vector map sources
* Designed to work with minimum dependencies (only apache & php required)
* Simple and documented blocks for easy integration and development
* No need to install any software, works with Web browser!
* Usable with range of devices: desktops, laptops, tablets, mobiles and custom terminals
* Better OPSEC when operating on denied areas: EUD does not contain any software or data
* Better OPSEC when operating on denied areas: you can obtain EUD's 'in country'
* On boarding third party members is easy, share URL and off they go. No need for VPN's, SW installs, certificates etc.
* After mission OPSEC: flush the EdgeMap MicroSD card and trash that RPi4

## Videostreams

* 10 x video stream overlays from [Zoneminder](https://github.com/ZoneMinder/ZoneMinder/) surveillance system
* Zoneminder server presence detection and video on/off control on map UI
* ZM auth api token is currently manually provided to UI load url.

## Target display

* Full MIL-STD-2525 (and APP6) symbology via excellent [milsymbol project](https://github.com/spatialillusions/milsymbol)
* Example implementation of Cursor On Target (CoT) GeoJSON target display
* CoT targets with controllable tail trace
* Example of high rate navigation target display with smooth 20 Hz update rate over websocket connection.

## Sensory integration

* Example for 'Sniper Control' status display over low latency websocket connection
* Can be utilized to develop other status displays if required

## Other features

* Coordinate Copy & Paste with two mouse clicks (select and copy)
* Simple Web UI suitable for desktop browsers and tables
* Since all resources are local, it's fast and resilient.

## Messaging and markers

* Small PoC implementation of tactical messages over websocket
* Marker creation and delivery over tactical message channel
* Needs 'tacmsgrouter' to be functional demo

## Compability

* Tested with Taky CoT clients
* curlcot - CoT client for taking CoT messages to local sqlite db for map display.

## Simulation tools

* cotsim - CoT simulation tool to feed CoT server with location data
* highrate - High rate target simulation tool (GPX → CSV → webSocket)

# Resilience

* How to create local and offline mbtiles from OSM data
* Minimize network attribution by being 'localhost' as much as possible
* Understand battle space requirements for tactical applications in cyber domain.
* Sometimes small is better
* Avoid vendor lock, kill switches & commercial traps
* Be [Executive Order (EO) 14028](https://www.whitehouse.gov/briefing-room/presidential-actions/2021/05/12/executive-order-on-improving-the-nations-cybersecurity/) compliant
 

