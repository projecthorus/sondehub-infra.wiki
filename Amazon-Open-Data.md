Sondehub.org aggregates telemetry data that is uploaded from community run radiosonde receiver stations (currently only [radiosonde_auto_rx](https://github.com/projecthorus/radiosonde_auto_rx/wiki) though others are welcome to contribute!). Weather balloons are launched from numerous weather organisations around the world, with the data used to build weather models such as the [GFS](https://www.ncdc.noaa.gov/data-access/model-data/model-datasets/global-forcast-system-gfs) and [ECMWF](https://www.ecmwf.int/). The goal of SondeHub is collect the community-sourced data in a central location to allow organisations to develop their own models and forecasting, and to assist hobbyists in the recovery of the radiosondes themselves (which are otherwise discarded).

Weather balloons are typically launched to coincide with the common model cycles of 00:00Z, 06:00Z, 12:00Z, and 18:00Z, with the most common launches occurring for 00Z and 12Z. The launches generally occur ~45 minutes prior to the model time, e.g. 11:15Z for a 12Z model. Some stations will launch balloons on-demand to capture data on unusual weather systems, or to assist with fire-weather forecasting. These launches typically fly radiosondes which report timestamped data including positional information (latitude / longitude / altitude), wind speed/direction, temperature, humidity, and pressure. Altitude of 25-30km may be reached.

In addition to regular radiosonde launches, some stations launch additional sensors, the most common of which are Ozone sensors. These launches generally occur less regularly due to the higher cost of these sensors.


Data Access
==
Data is stored Amazon S3 and can be access by using AWS S3 tools. Alternatively basic access is available using our Python SDK. Sonde data is uploaded as soon as it is received by the contributing station.

### SDK
#### Install SDK
```sh
pip3 install sondehub # todo add examples
```

#### Example
```python
import sondehub
frames = sondehub.download(serial="serial", datetime_prefix="2018-10-01")
```

### Amazon
Since data is stored in Amazon it can be downloaded quickly from an EC2 instance rather than downloading the data to your local machine. You can utilise Amazons SDKs or CLI to do this. 

#### CLI Example
```sh
aws s3 cp -r s3://sondehub-open-data/serial/{serial}/ /tmp/sonde_data
```

Data Types and Structure
==
Frames are uploaded as JSON files in the S3 bucket as they are received by our servers. They are uploaded in [Universal Sonde Telemetry Format](https://github.com/projecthorus/radiosonde_auto_rx/wiki/SondeHub-DB-Universal-Telemetry-Format) and are indexed by datetime. No filter, or modification of the frames has occurred at this point and it's the users responsibility to check all required fields are acceptable for your use case.

Some important notes:
 - data hasn't be normalised in anyway
 - SondehubV1 API is forward to SondehubV2 however only has a subset of available fields available. This can be filtered out by using checking for `SondehubV1` in the `software_name` field
 - All data prior to 2021 has been imported from SondehubV1
 - ⚠️ The data provided by most decoders should be considered to be uncalibrated, due to limited information on sensor calibration.

### Data Types
[Universal Sonde Telemetry Format](https://github.com/projecthorus/radiosonde_auto_rx/wiki/SondeHub-DB-Universal-Telemetry-Format) provides a JSON object per frame.
```json
    {
            "subtype": "SondehubV1",
            "temp": "-61.2",
            "manufacturer": "SondehubV1",
            "serial": "S4640152",
            "lat": "44.20318",
            "frame": "6147",
            "datetime": "2021-02-04T00:32:30.157239Z",
            "software_name": "SondehubV1",
            "humidity": "1.9",
            "alt": "22010",
            "vel_h": "6.5",
            "uploader_callsign": "F4ERG",
            "lon": "-2.50013",
            "software_version": "SondehubV1",
            "type": "SondehubV1",
            "time_received": "2021-02-04T00:32:30.157239Z",
            "position": "44.20318,-2.50013"
    }
```
### Data Structure
The S3 bucket `sondehub-open-data` is partitioned into `/date/` and `/serial/{serial}/`.

#### `/date/` 

```
Format: s3://sondehub-open-data/date/${ISODATE}-${SERIAL}-${GUID}.json
Example: s3://sondehub-open-data/date/2021-02-04T01:50:30.017123Z-S2950048-0776298b-b099-46fc-a77d-693823a38580.json
```

#### `/serial/` 

```
Format: s3://sondehub-open-data/serial/${SERIAL}/${ISODATE}-${GUID}.json
Example: s3://sondehub-open-data/serial/DFM-19029884/2021-02-04T01:50:30.100357Z-3c03ad12-f23d-48cf-b902-70b535980e66.json
```

### XDATA

xdata field can be decoded based on the vendors specifications. For more details checkout [NOAA's XDATA specification](ftp://aftp.cmdl.noaa.gov/user/jordan/iMet-1-RSB%20Radiosonde%20XDATA%20Daisy%20Chaining.pdf).  