This page provides some guidance on the serial number formats used by SondeHub, and what needs to be used when submitting recovery reports.

(Still a work in progress)

# Vaisala Sondes
## RS41-SG/SGP/SGM
* **Location:** Sticker at the base of the sonde (near the antenna), **and** printed on the sensor stalk.
* **Format:** One letter, followed by 7 numbers e.g. T1234567 
  * More information on the serial number format is [available here.](https://www.vaisala.com/sites/default/files/documents/Vaisala-Radiosonde-RS41-Serial-Number-2021.pdf)

![RS41_Overview](https://github.com/projecthorus/sondehub-infra/assets/1040275/946dda50-864a-4fa0-9d5f-d9c6e3624c2d)


## RS41-NG (United States National Weather Service Variant)
* **Location:** _**Use the number on the sensor stalk (see image above), not the number on the sticker!**_
* **Format:** One letter, followed by 7 numbers e.g. T1234567 
  * More information on the serial number format is [available here.](https://www.vaisala.com/sites/default/files/documents/Vaisala-Radiosonde-RS41-serial-number-9.2024_0.pdf)

The format on the sticker is YYDDD-xxXXXX, which can be translated into the 'regular' format, by converting:
- YY to a letter based on the PDF linked above.
- DDD (day of year) to a week number and day-of-week
- Using the last 4 digits of the xxXXXX section. Unsure what happens if we get a higher number than 9999 in here!

## RS92-SGP
* **Location:** Sticker at the base of the sonde (near the antenna).
* **Format:** One letter, followed by 7 numbers e.g. M1234567 
  * More information on the serial number format is [available here.](https://www.vaisala.com/sites/default/files/documents/Vaisala%20Radiosonde%20RS92%20Serial%20Number.pdf)

![RS92_overview](https://github.com/projecthorus/sondehub-infra/assets/1040275/c97b816d-0fb6-4b58-b958-4c1c3e66ef34)


# Graw
## Graw DFM-17
* **Location:** Sticker on side of radiosonde
* **Format:** 
  * On Radiosonde: 5 digits, dash, 6 digits. e.g AABBB-CCCCCC
  * Used on SondeHub: 8-digit number, AACCCCCC (e.g. 20162-037039 -> 20037039)

![dfm17_overview](https://github.com/projecthorus/sondehub-infra/assets/1040275/257504f0-16b9-4173-bcd6-90e2218d472d)

## DFM09
* **Location:** Sticker on side of radiosonde.
* **Format:** 6-digit number.

![dfm09_serial](https://github.com/projecthorus/sondehub-infra/assets/1040275/d95d2369-4051-480d-b95a-c76d7ca40fcd)


# Meteomodem
## Meteomodem M10
* **Location:** Sticker on side of radiosonde.
* **Format:** 
  * On radiosonde: 3 digits, single digit, 5 digits
  * Used on SondeHub: Same as on radiosonde, but with dashes in-between number groups. e.g. 123-4-56789


## Meteomodem M20
* **Location:** Sticker on side of radiosonde.
* **Format:** 
  * On radiosonde: 3 digits, single digit, 5 digits
  * Used on SondeHub: Same as on radiosonde, but with dashes in-between number groups. e.g. 123-4-56789

# InterMet
## iMet-1 / iMet-4
iMet-1 and iMet-4 radiosondes do not transmit their serial number (usually a 5-digit number, on a label on either the box or sensor stalk) in their radio transmissions. Instead, receiving software like radiosonde_auto_rx generates a serial number based on the launch time and frequency.

**Do not submit a recovery report using the serial number printed on the radiosonde.**

If the radiosonde has been launched or received recently, look on the sondehub.org map (you may need to change the time range) and if the sonde is visible, use the serial number displayed on the map. If you are having issues finding it, please contact us at support@sondehub.org

![iMet-1](https://github.com/projecthorus/sondehub-infra/assets/1040275/3fc63689-df83-495d-a1e7-b10942cdf1b4)

## iMet-50 / iMet-54
* **Location:** Printed sticker on the sensor boom.
* **Format:** 8-digit number.

![iMet-54_overview](https://github.com/projecthorus/sondehub-infra/assets/1040275/1a94b3f3-28f5-4d43-91f5-db618de80202)



# Lockheed Martin Sippican (LMS)
## LMS6
TODO

# Meisei
## iMS-100
* **Location:** Sticker on side of radiosonde.
* **Format:** 7-digit number
![meisei_ims100](https://github.com/projecthorus/sondehub-infra/assets/1040275/ef539309-3b16-401b-ac57-1a3876bf257e)
(Thanks to Choong 9M2CEI/9V1CV for the photos!)

# Weathex
## WxR-301
* **Location:** Printed sticker at base of radiosonde.
* **Format:** 10-digit number.

![wxr301_overview](https://github.com/projecthorus/sondehub-infra/assets/1040275/468d0882-dd1c-4650-a755-012578f13e18)

