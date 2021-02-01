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

## Resources

### [ PUT ] sondes/telemetry
Adds decoded telemetry to Sondehub bus / database. 

#### Body
Body of the request should be a JSON array of [Universal Telemetry Format](https://github.com/projecthorus/radiosonde_auto_rx/wiki/Suggested-Universal-Sonde-Telemetry-Format). This request can be gzipped to save upload bandwidth.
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


