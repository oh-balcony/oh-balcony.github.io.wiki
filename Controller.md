Welches Board eignet sich am besten zur Steuerung der Balkonbewässerung?

Bisher wurde das Oh, Balcony-System nur mit einem Raspberry Pi 3 entwickelt (von Hermann). Oliver plant den Einsatz eines Arduinos.

## Raspberry Pi 3 Modell B

Vorteil: Linux on board. Sensoren lassen sich somit auch mit "high-level" Programmiersprachen (z.B. Python) ansprechen. Einfache HTTP-Kommunikation, da es unzählige gute Libraries gibt.

Nachteile:
* eventuell over-powered (CPU, RAM, HDMI, ...), daher höherer Stromverbrauch als Arduino bzw. ältere Raspberry Pi Modelle.
* Raspi hat keine analogen Eingänge, man braucht einen Analog-Digital-Wandler. Siehe [Beschreibung](https://learn.adafruit.com/reading-a-analog-in-and-controlling-audio-volume-with-the-raspberry-pi/connecting-the-cobbler-to-a-mcp3008).

Preis (Jänner 2017)
* € 45,29
* z.B. [bei Amazon](http://www.amazon.de/dp/B01CEFWQFA?smid=A3JWKAKR8XB7XF), [bei Conrad](https://www.conrad.at/de/raspberry-pi-3-model-b-1-gb-ohne-betriebssystem-1419716.html)

Nützliches Zubehör:
* Micro-SD-Karte
* Micro-USB Netzgerät mit mind. 2.5A, z.B. [bei Conrad](https://www.conrad.at/de/usb-ladegeraet-steckdose-hn-power-hnp15-microusbl6-ausgangsstrom-max-2500-ma-1-x-micro-usb-raspberry-pi-3-geeignet-1426025.html)
* T-Cobbler Breakout, z.B. [bei adafruit](https://www.adafruit.com/products/1754), [bei Amazon](https://www.amazon.de/dp/B00NWA2AS0/)
* Breadboard, z.B. [bei Conrad](https://www.conrad.at/de/steckplatine-selbstklebend-polzahl-gesamt-830-l-x-b-x-h-165-x-55-x-85-mm-eic-102-1-st-526835.html)
* Analog-Digital-Wandler ADC-Chip (MCP3008), z.B. [bei Conrad](https://www.conrad.at/de/datenerfassungs-ic-analog-digital-wandler-adc-microchip-technology-mcp3008-ip-extern-pdip-16-651456.html)
* Relays zum Schalten der Pumpe und der Ventile, z.B. [bei Amazon](https://www.amazon.de/dp/B00X3VRMPY/)

## Arduino/Genuino MKR1000
Genuino MKR1000 has been designed to offer a practical and cost effective solution for makers seeking to add WiFi connectivity to their projects with minimal previous experience in networking.
The design includes a Li-Po charging circuit that allows the Genuino MKR1000 to run on battery power or external 5V, charging the Li-Po battery while running on external power. Switching from one source to the other is done automatically.
A good 32 bit computational power similar to the Zero board, the usual rich set of I/O interfaces, low power WiFi with a Cryptochip for secure communication, and the ease of use of the Arduino Software (IDE) for code development and programming. All these features make this board the preferred choice for the emerging IoT battery-powered projects in a compact form factor.

[Produktlink](https://www.arduino.cc/en/Main/ArduinoMKR1000)

Get started - https://www.hackster.io/charifmahmoudi/arduino-mkr1000-getting-started-08bb4a?ref=challenge&ref_id=23&offset=3

Bausatz mit WLAN (Preis: ca. 31€ plus Steuern plus Transport)

## Arduino/Genuino Yún Shield

https://www.arduino.cc/en/Main/ArduinoBoardYun

- https://www.arduino.cc/en/Tutorial/YunSysupgrade (Webinterface, Systemupgrade)
- https://www.arduino.cc/en/Tutorial/YunPackageManager (Package Manager)


## Arduino Allgemein

- https://store.arduino.cc/product/A000043 (GSM Shield, 70€)
- https://store.arduino.cc/product/E000024 (+ 48 input/outputs, 20€, Texas instrument only?)
- https://store.arduino.cc/product/E000067 (sehr günstiger Bausatz, 12 I/O, 11€)
- https://store.arduino.cc/product/GBX00053 (günstiger Bausatz, 20 I/O, 20€)

## Starter Kits

* Arduino: https://www.arduino.cc/en/Main/ArduinoStarterKit
* Starter Kit: https://www.cooking-hacks.com/starter-kit
* Fritzing: http://fritzing.org/fritzing-creatorkit/
* Lernkit+Feuchtigkeitssensor: https://www.amazon.de/Lernset-für-Arduino-Grundausstattung-Feuchtigkeitssensoren/dp/B00P0UME7M/ (65€)
* Seed: http://www.amazon.com/Arduino-Sidekick-Basic-Kit-Version/dp/B007B14HM8/ (32€)
