Sondehub aggregates telemetry data that is uploaded from community run radiosonde receiver stations (currently only [radiosonde_auto_rx](https://github.com/projecthorus/radiosonde_auto_rx/wiki) though others are welcome to contribute!). Weather balloons are launched from numerous weather organisations around the world, with the data used to build weather models such as the [GFS](https://www.ncdc.noaa.gov/data-access/model-data/model-datasets/global-forcast-system-gfs) and [ECMWF](https://www.ecmwf.int/). The goal of SondeHub is collect the community-sourced data in a central location to allow organisations to develop their own models and forecasting, and to assist hobbyists in the recovery of the radiosondes themselves (which are otherwise discarded).

Sondehub is based around Amazon-Web-Services (AWS), and this repository serves as a place to configure the various configuration scripts and lambdas (Python scripts) that are used to keep Sondehub running. The wiki section of this repository is currently serving as a temporary API reference, until a better solution is set up.

We have also recently supported collecting and [displaying](https://amateur.sondehub.org/) data for amateur high-altitude balloon launches!

## Dashboard
You can find the SondeHub infrastructure dashboard [here](https://cloudwatch.amazonaws.com/dashboard.html?dashboard=SondeHub&context=eyJSIjoidXMtZWFzdC0xIiwiRCI6ImN3LWRiLTE0Mzg0MTk0MTc3MyIsIlUiOiJ1cy1lYXN0LTFfZ2NlT3hwUnp0IiwiQyI6IjNuOWV0Y2ZxZm9zdm11aTc0NTYwMWFzajVzIiwiSSI6InVzLWVhc3QtMTo0ODI5YmQ4MC0yZmYzLTQ0MDktYjI1ZS0yOTE4MTM5YTgwM2MiLCJNIjoiUHVibGljIn0=).

## Statistics

**Stations:**

![total](https://img.shields.io/badge/dynamic/json?label=Total&query=totals.unique_callsigns&suffix=%20Stations&url=https%3A%2F%2Fapi.v2.sondehub.org%2Flisteners%2Fstats&style=for-the-badge)
[![radiosonde_auto_rx](https://img.shields.io/badge/dynamic/json?label=radiosonde_auto_rx&query=radiosonde_auto_rx.unique_callsigns&suffix=%20Stations&url=https%3A%2F%2Fapi.v2.sondehub.org%2Flisteners%2Fstats&style=for-the-badge)](https://github.com/projecthorus/radiosonde_auto_rx)
[![rdzTTGOsonde](https://img.shields.io/badge/dynamic/json?label=rdzTTGOsonde&query=rdzTTGOsonde.unique_callsigns&suffix=%20Stations&url=https%3A%2F%2Fapi.v2.sondehub.org%2Flisteners%2Fstats&style=for-the-badge)](https://github.com/dl9rdz/rdz_ttgo_sonde)
[![RS41Tracker](https://img.shields.io/badge/dynamic/json?label=RS41Tracker&query=RS41Tracker.unique_callsigns&suffix=%20Stations&url=https%3A%2F%2Fapi.v2.sondehub.org%2Flisteners%2Fstats&style=for-the-badge)](http://escursioni.altervista.org/Radiosonde/)
[![SondeMonitor](https://img.shields.io/badge/dynamic/json?label=SondeMonitor&query=SondeMonitor.unique_callsigns&suffix=%20Stations&url=https%3A%2F%2Fapi.v2.sondehub.org%2Flisteners%2Fstats&style=for-the-badge)](https://www.coaa.co.uk/sondemonitor.htm)

**Recoveries:**

![reported](https://img.shields.io/badge/dynamic/json?label=Reported&query=total&suffix=%20Sondes&url=https%3A%2F%2Fapi.v2.sondehub.org%2Frecovered%2Fstats&style=for-the-badge)
![recovered](https://img.shields.io/badge/dynamic/json?label=Recovered&query=recovered&suffix=%20Sondes&url=https%3A%2F%2Fapi.v2.sondehub.org%2Frecovered%2Fstats&style=for-the-badge)
![lost](https://img.shields.io/badge/dynamic/json?label=Lost&query=failed&suffix=%20Sondes&url=https%3A%2F%2Fapi.v2.sondehub.org%2Frecovered%2Fstats&style=for-the-badge)
![chasers](https://img.shields.io/badge/dynamic/json?label=Chasers&query=chaser_count&suffix=%20Chasers&url=https%3A%2F%2Fapi.v2.sondehub.org%2Frecovered%2Fstats&style=for-the-badge)

As of January 6 2023:

* ~520 individual radiosondes observed per day.
* 344,000 individual radiosondes observed.
* 9.4 million telemetry frames uploaded per day.
* 350/787 launch sites covered.

## API Information:
* [API Documentation](https://github.com/projecthorus/sondehub-infra/wiki/API-(Beta))
* [Access via the Amazon Open Data Program](https://github.com/projecthorus/sondehub-infra/wiki/Amazon-Open-Data)
* [Telemetry Format Description](https://github.com/projecthorus/sondehub-infra/wiki/SondeHub-Telemetry-Format)

### SondeHub Uploading Support

Manufacturer | Model | [Radiosonde Auto RX](https://github.com/projecthorus/radiosonde_auto_rx)* | [RDZ TTGO](https://github.com/dl9rdz/rdz_ttgo_sonde)* | [dxlAPRS-SHUE](https://github.com/Eshco93/dxlAPRS-SHUE)* | [SondeMonitor](https://www.coaa.co.uk/sondemonitor.htm)* | [RS41Tracker](http://escursioni.altervista.org/Radiosonde/)*
-|-|-|-|-|-|-
Vaisala | RS92-SGP/NGP | :heavy_check_mark: | :heavy_check_mark: | :question: | :x: | :x:
Vaisala | RS41-SG/SGP/SGM | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:
Graw | DFM06/09/17 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
Meteomodem | M10 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
Meteomodem | M20 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:
Intermet Systems | iMet-1 | :heavy_check_mark: | :x: | :question: | :x: | :x:
Intermet Systems | iMet-4 | :heavy_check_mark: | :x: | :heavy_check_mark: | :x: | :x:
Intermet Systems | iMet-54 | :heavy_check_mark: | :x: | :question: | :x: | :x:
Lockheed Martin | LMS6-400/1680 | :heavy_check_mark: | :x: | :x: | :x: | :x:
Meisei | iMS-100 | :heavy_check_mark: | :x: | :question: | :x: | :x:
Meteo-Radiy | MRZ (400 MHz) | :heavy_check_mark: | :heavy_check_mark: | :question: | :x: | :x:
Meteosis | MTS01 | :heavy_check_mark: | :x: | :x: | :x: | :x:

\* Limited weather support see [Radiosonde Auto RX Support Matrix](https://github.com/projecthorus/radiosonde_auto_rx/wiki#radiosonde-support-matrix)

\* Limited weather support see [RDZ TTGO Radiosonde Support Matrix](https://github.com/dl9rdz/rdz_ttgo_sonde#radiosonde-support-matrix)

\* Limited weather support see [dxlAPRS-SHUE](https://github.com/Eshco93/dxlAPRS-SHUE#additional-information)

\* Limited weather support see [SondeMonitor](https://www.coaa.co.uk/sondemonitor.htm)

\* Limited weather support see [RS41Tracker Changelog](http://escursioni.altervista.org/Radiosonde/dl.php?name=ChangeLog.txt)

## Supporting Us
The big ElasticSearch cluster that drives Sondehub is certainly not free to operate! You can help support us with a small monthly donation via Patreon: https://www.patreon.com/sondehub

## Contacts
* [Mark Jessop](https://github.com/darksidelemm) - vk5qi@rfhead.net
* [Michaela Wheeler](https://github.com/TheSkorm) - radiosonde@michaela.lgbt

You can often find us in the #highaltitude IRC Channel on Libera Chat.