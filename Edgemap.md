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

## Resilience

* How to create local and offline mbtiles from OSM data
* Minimize network attribution by being 'localhost' as much as possible
* Understand battle space requirements for tactical applications in cyber domain.
* Sometimes small is better
* Avoid vendor lock, kill switches & commercial traps
* Be [Executive Order (EO) 14028](https://www.whitehouse.gov/briefing-room/presidential-actions/2021/05/12/executive-order-on-improving-the-nations-cybersecurity/) compliant
 

# EdgeMap resilience

EdgeMap is created as an resilience example, where your Operating System image is created from source code which you have at hand. Buildroot build can be kept offline and on premises, supporing your mission critical deployment tasks in any situation. This same approach can be used with OSM map data creation, where mbtiles are produced 'on prem' as well. This makes it possible to have security of supply and resilience for solution to be available in any circumstances.

With this approach we can be [Executive Order (EO) 14028](https://www.whitehouse.gov/briefing-room/presidential-actions/2021/05/12/executive-order-on-improving-the-nations-cybersecurity/) compliant and produce SBOM automatically on build:

![rpi-edgemap-front-page](https://github.com/resiliencetheatre/rpi-edgemap/assets/106636327/a13cf552-aaa2-4051-8568-98eb07f911b0)

# Typical use cases

EdgeMap can be deployed for fast prototyping or product development. It's main purpose is to offer understandable & working codebase for sensor developers, communication engineers and other groups who just like to have decent spatial illustration for their work.

You might use EdgeMap with CivTAK android software to experiment CoT message delivery for TAKY CoT server and make 'curlcot' to read those messages for EdgeMap visualization. Equally you can deploy totally off the grid capability with EdgeMap for your MANET/MESH or Private LTE segment - so no more that LTE router to provide gateway for Google maps.

Experimenting highrate navigation solutions with EdgeMap allows you to check your highly manoeuvrable asset visualization on map with 10/20 Hz update rate. Integrate your Drone highrate GPS to EdgeMap and enjoy 20x more frequent updates of drone position. Correlate fast rate navigation solution with low latency video delivery with synchronized map visualization. 

![edge-with-networks](https://github.com/resiliencetheatre/rpi-edgemap/assets/106636327/f2a4664f-85fb-4f22-bbce-0c2785ba9642)

Edge Computing capability for different networks and applications. You can deploy solution to SATCOM for global access or in mobile delivery in Private or public LTE networks. Raspberry Pi4 image contains also [MACSEC layer2 encryption](https://resilience-theatre.com/wiki/doku.php?id=macsec:introduction), making it suitable for network piggybacking. You can deploy your covert team inside Hotel WIFI with Layer2 encryption and evade all IP layer monitoring solutions and minimize traceability. Since this solution keeps all data local, it's perfect match for low bandwidth custom radio solutions & denied areas. You can bridge message delivery over LORA and enjoy rich presentation by locally stored map data and application functionality. If you choose to go full blown tactical networks, presented solution gives you also application dominance with tactical networks operating globally in harsh conditions. No more VPN peoples or IT department excuses.

Please note that this UI is not complete 'ATAK alternative' and not by any means production ready solution. However, it proves that rich spatial applications can be built to small scale and deployed to most demanding environments - where big tech provided solutions often fails to deliver.

# Technical details

Illustration of components running on demonstration firmware on RaspberryPi4.

* apache & php with EdgeMap UI
* Taky - CoT server
* Simulation sources
* gwsocket as simple websocket server

![edgemap-details](https://github.com/resiliencetheatre/rpi-edgemap/assets/106636327/16ca0ca7-f267-4823-9715-f018de88ed7a)

# Demo video

* [Demo video](https://youtu.be/H_FkMLY24lM)