# Hardware
## Board Layout
Below is a copy of the copy of the schematics of the OpenAir Board, provided for easy reference. A high resolution PDF of the schematic should be part of the documentation package containing this document. The OpenAir Board is Open Hardware and the KiCAD source files of the board are available in the [project repository](https://github.com/OpenAirCgn/openairnode-hw) 


# TODO: Export Img & PDF from Repo

## Module Pinout
|Pin/Name|Signal|Type|Comment|
|-|-|-|-|
| 0 / PAD | GND | P | Ground | 
| 1 / GND | GND | P | Ground | 
| 2 / 3V3 | 3V3 | P | Supply Power | 
| 3 / EN | !RST | I | Module Enable, active high. Default HIGH, may be pulled low by BTN1 | 
| 4 | NC | NC |   | 
| 5 | NC | NC |   | 
| 6 / IO34 | VOX | I | MICS Sensor Input VOx | 
| 7 / IO35 | VRED | I | MICS Sensor Input VRed | 
| 8 / IO32 | RFM_RST | I/O | RFM95 LORA Module | 
| 9 / IO35 | RFM_SEL | I/O | RFM95 LORA Module | 
| 10 / IO25 | SCK | I/O | SPI serial clock, RFM95 | 
| 11/ IO26 | MOSI | I/O | SPI MOSI, RMF95 | 
| 12 / IO27 | MICS_PRE | I/O (O) | MICS Sensor Preheater | 
| 13 / IO14 | MICS_EN | I/O (O) | MICS Sensor Enable | 
| 14 / IO12 | SENS_EN1 | I/O (O) | Enable external sensor module | 
| 15 / GND | GND | P | Ground | 
| 16 / IO13 | SENS_EN2 | I/O (O) | Enable external sensor module | 
| 17 | NC | I/O(NC) |   | 
| 18 | NC | I/O(NC) |   | 
| 20 | NC | I/O(NC) |  | 
| 21 | NC | I/O(NC) |  | 
| 22 | NC | I/O(NC) |  | 
| 23 / IO15 | MISO | I/O (I) | SPI MISO, RFM95 | 
| 24 / IO2 | LED | I/O (O) | LED | 
| 25 / IO0 | BOOTMODE | I/O (I) | BOOTMODE selector, typically HIGH, may be pulled low by BTN2 | 
| 26 / IO4 | EXT_LED | I/O (O) | External LED connector | 
| 27 / IO16 | U2TXD | I/O (O) | TX of 2nd UART (typically SDS 1011 particulate sensor) | 
| 28 / IO17 | U2RXD | I/O (I) | RX of 2nd UART | 
| 29 / IO5 | FAN_PWM | I/O (O) | Control of fan speed | 
| 30 / IO18 | SDA | I/O | I2C SDA | 
| 31 / IO19 | SCL | I/O (O) | I2C clock | 
| 32 | NC | NC |  | 
| 33 / IO21 | RFM_DIO0 | I/O | RFM95 LORA Module  | 
| 34 / RXD0 | RXD | I/O | Primary UART, connected to FTDI for host programming | 
| 35 / TXD0 | TXD | I/O | Primary UART | 
| 36 / IO22 | RFM_DIO0 | I/O | RFM95 LORA Module | 
| 37 / IO23 | FAN_SENSE | I/O (I) | Fan signal pin | 
| 38 | GND | P | Ground | 

Pin numbers refer to pins on the module. Programming APIs typically expect the pin names. E.g. configuring the FAN_SENSE would require 23 (IOS23) as configuration parameter not 37 (the position on the ESP32 module).

Type is: NC=not connected, P=Power, I=Input, I/O=Input/Output, first value are possible configurations, usage on OpenAir board are in (parentheses).

## Onboard Peripherals
### USB transceiver
The board contains a micro USB port connected via an FT231 USB Serial Adapter to one of the ESP32 module’s UART ports for programming the device without the use of additional programming adapters. Besides programming and debugging, the serial connection can also be used for communication between the OpenAir board and a PC-based host.
### MICS-4514
The board contains a footprint for an optional MICS 4514 NO2/CO Sensor [MICS 4514].
### SI7006-A20
The board contains a footprint for an optional Si 7006 A20 [Si 7006 A20] Humidity and Temperature sensor.

### NV Memory
The board contains a SO-8 footprint for external EEPROM memory. E.g. [CAT24C64-D].
### LORA
The board contains a footprint for an optional HopeRF RFM95W [RFM95w] LoRa transceiver.
### Fan driver
The board contains driver circuitry for 5V fans. A high side switch can be used to enable and disable the fan or to specify fan power by a low frequency PWM signal. A “tachometric” pin can be connected to provide fan speed feedback to the system. A flyback diode protects the rest of thee circuit from inductive motor loads.
### Misc
Furthermore, the board contains an onboard LED as well as a connection for an external LED, two buttons (one of which may be used, the other is connected to the “module enable” pin to provide reset.) The board contains an external UART, mainly for connecting a SDS011 PM sensor, and two expansion board connectors, described in the following section.

# TODO add photo

OpenAir board with connectors, left to right
* LoRa antenna u.fl connector (top left), mounting hole for solder whip antenna
* 2.54mm pitch 7 pin UART/SDS011 connector (bottom left)
* 2.54mm pitch 3 pin fan connector
* 2 x 8 pin module connector (one populated, one unpopulated)
* 4 pin 1.27mm pitch external power and LED connector (bottom right, unpopulated)
* Micro USB connector (top right)
The ESP32 module featured in the photo contains an onboard PCB antenna for 2.4GHz communication (WIFI / Bluetooth LE). It can alternatively be populated with an ESP32 module with an u.fl antenna connector instead of the built-in antenna.

## Expansion Boards
### Module Connector
The OpenAir board contains two 8-pin module connectors, intended to provide a general purpose interface for connecting additional sensors. The pinout is as follows:

| PIN | Name | Function | Comment | 
|-----|------|----------|---------|   
| 1 | 3.3V | Power | 3.3V power supply from OpenAir to module | 
| 2 | 5V | Power | Unregulated 5V power supply from OpenAir to module | 
| 3 | GND | Power | Common power and signal ground | 
| 4 | ID1 | Out | Module connector identification | 
| 5 | SCL | Out | I2C clock | 
| 6 | ID2 | Out | Module connector identification / RFU | 
| 7 | SDA | IO | I2C data | 
| 8 | EN | Out | Module enable | 

# TODO add pinout diagram

The module communicates with the OpenAir board via I2C. The OpenAir board acts as bus master, the module contains one or more I2C slaves. The ID1 pin is tied to GND on module connector 1 and to 3.3V on module connector 2. Modules may use this signal to change their I2C addresses based on the connector they plugged in, avoiding address collisions when two identical or similar modules are connected simultaneously. ID2 is currently tied to GND, but may be used in future updates to either provide up to four different module identification options or for another purpose. The enable signal may be used by modules to power down circuitry when not in use. This is especially useful for sensors with high power requirements to reduce dissipated heat or in battery powered applications.

The pinout also allows for a four pin connection with a standard 2.54mm header. In this case, only pins 1,3,5 and 7 are used. This may be useful for small, low cost, low power sensors. 

Note that the provided power rails cannot be used directly for low noise analog circuitry. The 3.3V rail is shared with OpenAir digital circuitry and the 5V rail is directly forwarded from the OpenAir power input. For precise voltage references and low noise circuits, further filtering or voltage generation is required.

Mechanical connectors are small form factor, IDC-style plugs that mate with standard 1.27mm ribbon cable. Besides the electrical connection, the module connector consists of a recommended mechanical size (100 x 90mm) and recommended mounting holes (M3, 84mm square). 

### Quadsense
The Quadsense expansion board contains a Bosch BME280 humidity / pressure / temperature sensor, an Analog Devices LTC2497 low noise eight channel 16 bit differential analog to digital converter [LTC2497], four Alphasense B4-type gas sensors with Alphasense ISB support boards and  a separate 4.11V voltage regulator. The voltage is used to generate a low noise power supply for the LTC2497. It is further filtered down in order to provide a clean analog power supply for the Alphasense potentiostat circuits. 

Besides hosting the support circuitry, the board doubles as a mechanical mount for the Alphasense sensors. To protect the circuitry from environmental factors, the board is mainly populated on the back side (with the exception of the BME280 sensor). 

Note: The footprint of the BME280 sensor is mirrored on the first revision of the board, so it is not directly soldered to the board but connected through wires instead.
The following photos show the Quadsense board, top and bottom. Most of the space is obviously used for mounting and holding the Alphasense sensor boards. Their bottom facing connectors connect through the Quadsense board.

# TODO add Quadsense fotos and schematics

### UART / Nova SDS 011
The OpenAir board contains a 7-pin connector with 5V power supply and UART. The pinout corresponds directly to the Nova SDS011 particle matter sensor. The OpenAir board mounting holes are designed so that it can be mechanically connected back-to-back to the SDS011. 

## Enclosure
The OpenAir board can be mounted together with an expansion board and a SDS011 sensor into a compact, waterproof enclosure. Outer parts of the enclosure are made from plastic construction tubing (~15cm DN110 tube and a DN125 end cap). Inner parts are 3d printed, but can also be made with other production techniques, e.g.  laser cut or injection molding.

The OpenAir controller itself sits in a frame that forms an enclosure together with two extension modules. The enclosure splits the DN110 tube into two circle segments, exposed to air flowing from bottom to top, exposing the sensors to ambient air close to the intake. A barrier with a fan above the main enclosure ensures a steady air flow. A cross-shaped spacer at the top of the inner unit extends beyond the DN110 diameter but fits into the DN125 cap. It holds the inner unit in place, centers the DN125 cap above it and forms an air exhaust path.

# TODO Add pictures





