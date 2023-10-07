As of August 2023, SondeHub runs an API suitable for directing traffic from [Helium Network](https://www.helium.com/) trackers to, using the [Helium HTTP integration](https://docs.helium.com/console/integrations/http/). 
Users with Helium trackers on their balloon flights can configure their Helium network account to send received ('uplinked') telemetry directly to a SondeHub API which will result in the payload position being displayed on the SondeHub-Amateur tracker.


## Setting up a Helium Tracker
TODO
* Known-working boards
* Code that runs on them
* How to set up payload decoding in Helium.

## Payload Decoder Requirements
The SondeHub Helium API expects the following structure to be submitted as a POST request (this appears to be the default):
```
{
    "decoded": {
        "payload": {
            // Decoded payload telemetry fields in here
        }
    },
    "hotspots": [
        {
            // Per-Hotspot receiver information here
        },
        {
            // More hotspot data
        }
    ],
    "name": "Your_Tracker_Name",
    "payload": "raw base64 payload data",
    "reported_at": 1692863544622, // Packet report time, converted into a datetime for the packet.
    "raw_packet": "raw base64 packet"
}
```

We use the `name` field as the payload callsign shown on the tracker, so ensure you set this appropriately, and try and not make it too long! We also use the `reported_at` time as the date/time for the uploaded packet.

The decoded payload telemetry fields *must* include:
* `latitude` - as Decimal Degrees
* `longitude` - as Decimal Degrees
* `altitude` - in metres (usually above-sea-level)

We will also extract the following fields and convert them for use on SondeHub-Amateur:

Helium Field Name | SondeHub Field Name | Description
------------------|---------------------|------------
sats | sats | Number of GNSS satellites used in the position fix. (If set to 0, the position will be hidden on the tracker map.)
battery | batt | Battery voltage (V)
speed | speed | Speed-over-ground (kph)
heading | heading | Heading-over-ground in degrees True
temperature | temp | Payload internal temperature (˚C)
ext_temperature | ext_temperature | Payload external temperature (˚C)
ext_pressure or pressure | ext_pressure | Atmospheric Pressure (hPa)
ext_humidity | ext_humidity | Relative Humidity (%)
accel_x | accel_x | Accelerometer X reading (G)
accel_y | accel_y | Accelerometer Y reading (G)
accel_z | accel_z | Accelerometer Z reading (G)
gyro_x | gyro_x | Gyroscope X reading (˚/s)
gyro_y | gyro_y | Gyroscope Y reading (˚/s)
gyro_z | gyro_z | Gyroscope Z reading (˚/s)
illuminance | illuminance | Illuminance (lux)

We also store the `raw_packet` data as `raw`, and the `raw_payload` data as `payload.

If you want more fields added, please email us at support@sondehub.org!

From the per-hotspot data, we extract and use:
* `name` - as the uploader callsign value.
* `reported at` - as the per-receiver time received value.
* `latitude` and `longitude` - as the uploader position.
* `spreading` - Displayed on the tracker as `Helium (spreading)`
* `snr`, `rssi`, `frequency` - For additional metadata

All other data sent to the API is discarded (e.g. account balance information, downlink URL).

## Adding the SondeHub API 
Refer to the [Helium HTTP Integration](https://docs.helium.com/console/integrations/http/) guide on how to add a HTTP integration for your tracker. You must set the endpoint type to `POST`, and the endpoint URL to `https://api.v2.sondehub.org/helium`
