| ⚠️  | This API is currently in Beta and might change or be offline at any time |
| --- | --- |


# REST Endpoint


**Endpoint:** `https://api.v2.sondehub.org/`

HTTPS is enforced. Requests are currently unauthenticated. 

## Required Headers

These headers must be configured. Incorrectly formed headers may cause requests to be dropped.

| Header | Description | Example |
| ------ | ----------- | ------- | 
| Date       | `<day-name>, <day> <month> <year> <hour>:<minute>:<second> GMT` as per [RFC7231](https://tools.ietf.org/html/rfc7231#section-7.1.1.2). This is used to calculate receiver time offset for correcting clients that have the incorrect time. | `Sun, 31 Jan 2021 00:21:45 GMT` |
| User-Agent | The software and version performing the telemetry upload  | autorx-1.4.1-beta5 |
| Content-Type | application/json | application/json |
| Content-Encoding (only if using gzip)| gzip | gzip |

***

## Resources


### [ PUT ] sondes/telemetry
Adds decoded telemetry to Sondehub bus / database. 

#### Body
Body of the request should be a JSON array of [Universal Telemetry Format](https://github.com/projecthorus/radiosonde_auto_rx/wiki/SondeHub-DB-Universal-Telemetry-Format). This request can be gzipped to save upload bandwidth.
```json
[
   { "serial": "...",},
   { "serial": "...",}
]
```

#### Returns
| Code | Description |
| -- | -- |
| 200 | Telemetry is uploaded |
| 500 | A backend server error occurred, retry the request at another time |

#### Example
```sh
curl --location --request PUT 'https://api.v2.sondehub.org/sondes/telemetry' \
--header 'User-Agent: test/1.2' \
--header 'Content-Type: application/json' \
--data-raw '[{ "software_name": "radiosonde_auto_rx", "software_version": "1.4.1-beta3", "uploader_callsign": "EXAMPLE", "datetime": "2021-01-29T10:42:04.001000Z", "manufacturer": "Vaisala", "type": "RS41", "serial": "EXAMPLE", "subtype": "RS41", "frame": 2893, "lat": -34.72075, "lon": 138.69275, "alt": 84.94508, "vel_v": 0.05159, "vel_h": 0.11635, "heading": 263.62818, "sats": 10, "batt": 3.0, "frequency": 401.501, "burst_timer": 65535, "snr": 35.5 }]'
```

***

### [ GET ] sondes/websocket
Gets a presigned URL for using to connect to the MQTT websocket endpoint

#### Returns
| Code | Description |
| -- | -- |
| 200 | Plain text URL of a signed URL to connect to websockets |
| 500 | A backend server error occurred, retry the request at another time |

#### Example
```sh
curl --location --request GET 'https://api.v2.sondehub.org/sondes/websocket'
wss://a2sgq5szfqum7p.iot.us-east-1.amazonaws.com/mqtt?X-Amz-Algorithm=AWS4-HMAC....
```


***

### [ GET ] sondes
Gets latest sonde data indexed by serial number.

#### Parameters
| Parameter            | Description                                                       | Example  |
| -------------------- | ----------------------------------------------------------------- | -------- |
| `lat` (optional)     | Latitude - if specified, `lon` and `distance` are required        | -34.9285 |
| `lon` (optional      | Longitude - if specified, `lat` and `distance` are required       | 138.6007 |
| `distance` (optional)| Distance in meters - if specified, `lat` and `lon` are required   | 100000   |
| `last` (optional)    | How far back to search in seconds. Defaults to 24hrs              | 60       |

#### Response
Returns a dictionary keyed by serial number of [Universal Sonde Telemetry](https://github.com/projecthorus/radiosonde_auto_rx/wiki/SondeHub-DB-Universal-Telemetry-Format)
```json
{
    "{serial}" : {...}
}
```

#### Example
```sh
curl "https://api.v2.sondehub.org/sondes?lat=-34.9285&lon=138.6007&distance=300000&last=43200"
```


***

### [ GET ] sondes/telemetry
Gets telemetry data from sondes

| ⚠️ |  Do not regularly poll this endpoint, it is rate limited. Use this to get the current state of all the radiosondes then use the [realtime API](https://pypi.org/project/sondehub/) to access streaming data. |
| -- | -- |

#### Parameters
| Parameter            | Description                                                       | Example  |
| -------------------- | ----------------------------------------------------------------- | -------- |
| `duration` (optional)| Either 3h, 6h, 1d, or 3d. Resolutions for each 3h=10 second, 6h=1 minute, 1d= 10m, and 3d=20 minute | `1d` |
| `serial` (optional)  | Specific serial under                                             | `S3441276` |
| `datetime` (optional)| End time to query. Defaults to now                                | `2021-02-02T11:27:38.634Z` |

#### Response
Returns a dictionary keyed by serial number of a dictionary of times with [Universal Sonde Telemetry](https://github.com/projecthorus/radiosonde_auto_rx/wiki/SondeHub-DB-Universal-Telemetry-Format) values

```json
{
    "{serial}" : { "{date}" : {}, ...}
}
```

| ⚠️ |  Although the rows are indexed by a time, you should use the datetime inside the universal sonde telemtry format instead as this is the time from the radiosonde it's self and no the bucket that was used to find the packet from the database |
| -- | -- |

#### Example
```sh
curl "https://api.v2.sondehub.org/sondes/telemetry?duration=3h"
```

***

### [ GET ] sonde/${serial}
Gets telemetry data for a sonde

#### Response
Returns an array of [Universal Telemetry Format](https://github.com/projecthorus/radiosonde_auto_rx/wiki/SondeHub-DB-Universal-Telemetry-Format)

```json
[
    {Universal Telemetry Format},
    ....
]
```

#### Example
```sh
curl "https://api.v2.sondehub.org/sonde/S0350360"
```


***

### [ GET ] listeners
Gets a list of stations that have reported a radiosonde in the last 3 days. Used as a legacy endpoint for sondehub.org

#### Response
Returns an array of objects containing listener data.

```json
[
    { "{name}" : {}, ...}
]
```

#### Example
```sh
curl "https://api.v2.sondehub.org/listeners"
```

### [ PUT ] listeners
Allows a station to upload their station information to the SondeHub database, for display on the SondeHub Tracker map. This endpoint can also be used to upload chase-car positions by setting the "mobile" setting to True

#### Body
Body of the request should be a JSON object containing station information in the following format:
```
{
    "software_name": "Software Name", # e.g. "radiosonde_auto_rx"
    "software_version": "Software version number", # e.g. "1.5.1"
    "uploader_callsign": "Uploader's callsign", # e.g. "CHANGEME_AUTO_RX"
    "uploader_position": [latitude, longitude, altitude], # Note: This may be set to null, which will result in the station position not appearing on the map.
    "uploader_antenna": "Uploader's antenna description",
    "uploader_contact_email": "user_contact_email@host.com", # Optional contact e-mail, to assist SondeHub admins in resolving faults.
    "mobile": false # Set to True to appear as a chase-car on the tracker map.
}
```

#### Returns
| Code | Description |
| -- | -- |
| 200 | Station Information is uploaded |
| 500 | A backend server error occurred, retry the request at another time |