## ESP32 Dev Board

You can use any other ESP32 dev board with enough flash memory to hold the firmware and OTA updates.

I used a 44-pin double type-C ESP32-S3 board since I had it in my storage.
You can [find it on AliExpress](https://www.aliexpress.com/w/wholesale-ESP32-Dual-Type-C-Development-Board.html).

![ESP32 Board](img/bom/esp32board-01.jpg)

## Display

Cronus uses popular MAX7219-driven 8x8 LED matrices, which can be easily found
on [AliExpress](https://www.aliexpress.com/w/wholesale-MAX7219-Dot-Matrix-Module.html).
**Be careful about board size** since two versions exist in the wild: the 128mm long and the 132mm.
You need the first one because the 132mm version has 1mm ugly gaps between matrices.

![Display board](img/bom/displayboard-01.jpg)

## DS3231 RTC Dev Board

Cronus optionally relies on an external DS3231-based real-time clock to keep time running even when the power is
disconnected. I used an inexpensive and convenient dev board
from [AliExpress](https://www.aliexpress.com/w/wholesale-DS3231-module.html).

![RTC Board](img/bom/rtcboard-01.jpg)
![RTC Board](img/bom/rtcboard-02.jpg)

## Motherboard

If you use the dev boards mentioned above, you can connect them using wires or using “motherboard”, which speeds up the
assembly process and makes connections more reliable.

In the [schematic/gerber](https://github.com/ashep/cronus/tree/main/schematic/gerber) directory, you can find ready to
use Gerber
files that you could send to your favourite PCB manufacturer like JLC PCB or PCB Way.

![Motherboard ](img/bom/mboard-01.jpg)

The PCB is simple and single-sided, so the manufacturing process is easy. In
the [schematic/gcode](https://github.com/ashep/cronus/tree/main/schematic/gcode) directory, you can find G-code files
suitable
for producing homemade PCBs using a CNC router.

The files are generated from the sources by [genpcb.sh](https://github.com/ashep/cronus/tree/main/schematic/genpcb.sh)
script, which uses the [pcb2gcode](https://github.com/pcb2gcode/pcb2gcode) tool.

![Motherboard](img/bom/mboard-02.jpg)

## USB Type C Connector Board

![USB Type C Connector Board](img/bom/usbconnector-01.jpg)

## Electronic Components

- 2 x 10K 1206 SMD resistors.
- 1 x 3K 1206 SMD resistor.
- 1 x photoresistor (TODO: specify the type).

## Nuts and bolts

- 8 x M3 screws and nuts.
- 4 x M2 screws and threaded inserts.

![Nuts and bolts](img/bom/nutsbolts-01.jpg)
