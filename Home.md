# TTN Ulm Node

Ziel dieses Repos ist die Entwicklung einer (oder mehrerer) eigener Nodes für die Ulmer TTN Community und aller Interessierten. 

## PCB 1

Günstige Node auf Basis eines Arduino Pro-Mini und RFM95. Einfaches Break-out Board und einfache Anschlüsse.

### Module

* Arduino Pro-Mini (Atmel Mega32)
* RFM95
* SMA, U.FL und Drahtantenne
* JST Stecker für Akku
* USB UART
* Ladelogik

### Preise

Möglichst günstig zu werden (aber nicht um jeden Preis) ist eines der Ziele dieses Boards. Wenn die Teile via Aliexpress direkt aus China bestellt werden und die Wartezeiten in Kauf genommen werden können, kommt man aktuell auf diese Preise (in Dollar, Stand Juli 2017).

* Aruino Pro-Mini: 1,70$ pro Stück wenn im 5er Pack
* RFM95: 7,50$ pro Stück im 2er Pack
* Platine: Ca. 0,50$ via dirtyPCB, 10x10cm Panel mit 4 Stück pro Panel, Protopack. 
* Stecker, Pins, etc.: 1$ (grobe Schätzung)
* Akku: Ca. 5$, je nach Kapazität.
* Offen: USB UART, Ladelogik

Summe: 15,70$ mit Akku

### Todos

* USB UART
* Bessere Antennenkombi
* Ladelogik

### PCB Files
* Kicad: https://github.com/verschwoerhaus/ttn-ulm-pcb/tree/master/projects/ttnulm


## PCB 2

ESP32 (oder ESP8266 je nach Preis) zusammen mit RFM95.


### Module 
* ESP32 / ESP8266
* RFM95
* SMA, U.FL und Drahtantenne
* JST Stecker für Akku (?)
* Ladelogik (?)

### Preise

* ESP32: Ca. 5$, ESP8266: Ca. 2$
* RFM95: 7,50$ pro Stück im 2er Pack
* Platine: Ca. 0,50$ via dirtyPCB, 10x10cm Panel mit 4 Stück pro Panel, Protopack. 
* Stecker, Pins, etc.: 1$ (grobe Schätzung)
* Akku: Ca. 5$, je nach Kapazität.
* Offen: Ladelogik

Summe: 19$ für ESP32, 16$ für ESP8266

### Todos
* ?

## Example Code
https://github.com/verschwoerhaus/ttn-ulm-pcb/blob/master/code/examples/muensterplatine-hello_world.ino