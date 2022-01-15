# XDATA Instrument Compatibility Table

Manufacturer | Name | ID | Identify | Decode
-|-|-|-|-
Innovative System Designs | V7 | 0x01 | :heavy_check_mark: | :x:
Vaisala | [OIF411](https://github.com/projecthorus/sondehub-infra/wiki/XDATA-Decoding#vaisala-oif411-notes) | 0x05 | :heavy_check_mark: | :heavy_check_mark:
. | CFH | 0x08 | :heavy_check_mark: | :x:
NOAA | FPH | 0x10 | :heavy_check_mark: | :x:
ETH Zurich | COBALD | 0x19 | :heavy_check_mark: | :heavy_check_mark:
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

&nbsp;|Instrument ID | Instrument Number | Ozone Pump Temperature | Ozone Current | Battery Voltage | Ozone Pump Current | External Voltage
:-|:-:|:-:|:-:|:-:|:-:|:-:|:-:
Hexadecimal | 05 | 01 | 08CA (signed int16) | 186A0 | 75 | 0B6 | 37
Decimal | 5 | 1 | 2250 | 100000 | 117 | 182 | 55
Conversion | - | - | *0.01 | *0.0001 | *0.1 | - | *0.1
Result | 5 | 1 | 22.5°C | 10.0000 uA | 11.7 V | 182 mA | 5.5 V

### OIF411 Diagnbostics XDATA Format

Sample data: `0501G12345670000000AICR` (21 characters)

&nbsp;|Instrument ID | Instrument Number | Serial Number | Diagnostics Word | Software Version
:-|:-:|:-:|:-:|:-:|:-:
Hexadecimal | 05 | 01 | G1234567 | 0000 | 000A
Decimal | 5 | 1 | - | - | 10
Conversion | - | - | - | Table A1  | *0.01
Result | 5 | 1 | G1234567 |  Default value, no diagnostics bits active | 0.10

**Table A1**

Code | Diagnostics Message
:-|:-:
0000 | Default value, no diagnostics bits active
0004 | Ozone pump temperature below −5 °C.
0400 | Ozone pump battery voltage (+VBatt) is not connected to OIF411.
0404 | Both “Ozone pump temperature below −5 ºC” and “Ozone pump battery voltage (+VBatt) is not connected to OIF411” are active at the same time.

### OIF411 Partial Pressure Calculation
