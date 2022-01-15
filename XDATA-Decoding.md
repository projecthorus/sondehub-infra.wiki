# XDATA Instrument Compatibility Table

Manufacturer | Name | ID | Identify | Decode
-|-|-|-|-
Innovative System Designs | V7 | 0x01 | :heavy_check_mark: | :x:
Vaisala | [OIF411](https://github.com/projecthorus/sondehub-infra/wiki/XDATA-Decoding#vaisala-oif411-notes) | 0x05 | :heavy_check_mark: | :heavy_check_mark:
. | CFH | 0x08 | :heavy_check_mark: | :x:
NOAA | FPH | 0x10 | :heavy_check_mark: | :x:
ETH Zurich | [COBALD](https://github.com/projecthorus/sondehub-infra/wiki/XDATA-Decoding#eth-zurich-cobald-notes) | 0x19 | :heavy_check_mark: | :heavy_check_mark:
Anasphere | SLW | 0x28 | :heavy_check_mark: | :x:
NOAA | POPS | 0x38 | :heavy_check_mark: | :x:
Particles Plus | OPC | 0x39 | :heavy_check_mark: | :x:
Scienterra | WVS | 0x3A | :x: | :x:
ETH Zurich | PCFH | 0x3C | :heavy_check_mark: | :heavy_check_mark:
Central Aerological Observatory | FLASH-B | 0x3D | :heavy_check_mark: | :heavy_check_mark:
. | TRAPS | 0x3E | :heavy_check_mark: | :x:
Meisei Electric | SKYDEW | 0x3F | :heavy_check_mark: | :x:
GasLab | CICANUM | 0x41 | :heavy_check_mark: | :x:
NOAA | POPS | 0x45 | :heavy_check_mark: | :x:

This table is mainly sourced from the NOAA XDATA Instrument ID Allocation [table](https://gml.noaa.gov/aftp/user/jordan/XDATA%20Instrument%20ID%20Allocation.pdf).

## Vaisala OIF411 Notes

The Vaisala OIF411 is an Ozone Interface Board that is used with the Science Pump Corporation ECC-6A or EN-SCI Z Ozone sensors. These two sensors are largely similar designs both using an electrochemical concentration cell (ECC) design to measure the amount of Ozone. The OIF411 has two data formats with lengths of 20 and 21 characters for measurements and diagnostics respectively.

### OIF411 Measurement XDATA Format

Sample data: `050108CA186A0750B637CR` (20 characters)

Field | Position | Length | Hexadecimal | Decimal | Conversion | Result
:-:|:-:|:-:|:-:|:-:|:-:|:-:
Instrument ID | 0 | 2 | 05 | 5 | - | 5
Instrument Number | 2 | 2 | 01 | 1 | - | 1
Ozone Pump Temperature | 4 | 4 | 08CA (signed) | 2250 | *0.01 | 22.5°C
Ozone Current | 8 | 5 | 186A0 | 100000 | *0.0001 | 10.0000 uA
Battery Voltage | 13 | 2 | 75 | 117 | *0.1 | 11.7 V
Ozone Pump Current | 15 | 3 | 0B6 | 182 | - | 182 mA
External Voltage | 18 | 2 | 37 | 55 | *0.1 | 5.5 V

### OIF411 Diagnostics XDATA Format

Sample data: `0501G12345670000000AICR` (21 characters)

Field | Position | Length | Hexadecimal | Decimal | Conversion | Result
:-:|:-:|:-:|:-:|:-:|:-:|:-:
Instrument ID | 0 | 2 | 05 | 5 | - | 5
Instrument Number | 2 | 2 | 01 | 1 | - | 1
Serial Number | 4 | 8 | G1234567 | - | - | G1234567
Diagnostics Word | 12 | 4 | 0000 | - | Table A1 | Default value, no diagnostics bits active
Software Version | 16 | 2 | 000A | 10 | *0.01 | 0.10

**Table A1**

Code | Diagnostics Message
:-|:-:
0000 | Default value, no diagnostics bits active
0004 | Ozone pump temperature below −5 °C.
0400 | Ozone pump battery voltage (+VBatt) is not connected to OIF411.
0404 | Both “Ozone pump temperature below −5 ºC” and “Ozone pump battery voltage (+VBatt) is not connected to OIF411” are active at the same time.

### OIF411 Partial Pressure Calculation

The Ozone partial pressure can be calculated using the decoded values along with the air pressure detected by the sonde.

TODO

## ETH Zurich COBALD Notes

The Compact Optical Backscatter Aerosol Detector is a lightweight backscatter instrument used to determine aerosol information including particle size and density. The COBALD is currently deployed at 17 sites worldwide with the majority of flights taking place at Jülich, Lindenberg (Germany), and Payerne, Zurich (Switzerland). The COBALD uses a single format XDATA measurement packet 30 characters long.

### COBALD Measurement XDATA Format

Sample data: `190213FFFE005FCF00359943912CCA` (30 characters)

Field | Position | Length | Hexadecimal | Decimal | Conversion | Result
:-:|:-:|:-:|:-:|:-:|:-:|:-:
Instrument ID | 0 | 2 | 19 | 19 | - | 19
Instrument Number | 2 | 2 | 02 | 2 | - | 2
Sonde Number | 4 | 3 | 13F | 319 | - | 319
Internal Temperature | 7 | 3 | FFE (signed) | -2 | *0.125 | -0.25°C
Blue Backscatter | 10 | 6 | 005FCF (signed) | 24527 | - | 24527
Red Backscatter | 16 | 6 | 003599 (signed) | 13721 | - | 13721
Blue Monitor | 22 | 4 | 4391 (signed) | 17297 | - | 17297
Red Monitor | 26 | 4 | 2CCA (signed) | 11466 | - | 11466

## ETH Zurich PCFH Notes

The Peltier Cooled Frost point Hygrometer is a lightweight water vapor instrument. The PCFH uses five XDATA packet types measuring 32, 26, 30, and 18 characters long. The type of packet can be identified by the two character PacketID found at positions 5-6 in each packet.

PacketID | Packet Type
:-:|:-:
00 | Individual instrument identification (10 s)
01 | Regular one second data, sub-sensor 1
02 | Regular one second data, sub-sensor 2
03 | Regular five second data
04 | Instrument status (10 s)

### PCFH Diagnostics XDATA Format (00)

Sample data: `3C010000011B062221` (18 characters)

Field | Position | Length | Hexadecimal | Decimal | Conversion | Result
:-:|:-:|:-:|:-:|:-:|:-:|:-:
Instrument ID | 0 | 2 | 3C | 60 | - | 60
Instrument Number | 2 | 2 | 01 | 1 | - | 1
PacketID | 4 | 2 | 00 | 0 | - | 0
Serial Number | 6 | 4 | 0001 | 1 | - | 1
Temperature PCB date | 10 | 2 | 1B | - | Table B1 | Nov 2017
Main PCB date | 12| 2 | 06 | - | Table B1 | Jun 2016
Controller FW date | 14 | 2 | 22 | - | Table B1 | Feb 2018
FPGA FW date | 16 | 2 | 21 | - | Table B1 | Jan 2018

**Table B1**