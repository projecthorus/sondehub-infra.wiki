This documentation was generated from the swagger specification of the API using the `swagger-markdown` tool.

Try out the API [here](https://generator.swagger.io/?url=https://raw.githubusercontent.com/projecthorus/sondehub-infra/main/swagger.yaml)

# SondeHub
SondeHub v2 API

## Version: 2.0.0

### Terms of service
<http://github.com/projecthorus/sondehub-infra>

**Contact information:**  
vk3fur@sondehub.org  

**License:** [Creative Commons BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/)

[Sondehub Infra](http://github.com/projecthorus/sondehub-infra)
### /sondes/telemetry

#### PUT
##### Summary

Adds decoded telemetry to Sondehub bus / database.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| Date | header | <day-name>, <day> <month> <year> <hour>:<minute>:<second> GMT as per RFC7231. This is used to calculate receiver time offset for correcting clients that have the incorrect time. | Yes | dateTime |
| User-Agent | header | The software and version performing the telemetry upload, eg:  `autorx-1.4.1-beta5` | No | string |
| body | body |  | Yes |  |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Telemetry logged |

#### GET
##### Summary

Gets telemetry data from sondes

##### Description

Do not regularly poll this endpoint, it is rate limited. Use this to get the current state of all the radiosondes then use the realtime API to access streaming data.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| duration | query | This is the max duration of time you'll receive data from. A lower value will result is higher resolution data. | No | string |
| serial | query | Specific serial under | No | string |
| datetime | query | End time to query. Defaults to now. Example: `2021-02-02T11:27:38.634Z` | No | dateTime |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Returns a dictionary keyed by serial number of a dictionary of times with SondeHub Telemetry values | [sonde_query_results_format](#sonde_query_results_format) |

### /sondes

#### GET
##### Summary

Gets latest sonde data indexed by serial number.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| lat | query | Latitude - if specified, lon and distance are required. Eg: -34.9285 | No | number |
| lon | query | Longitude - if specified, lat and distance are required Eg:  138.6007 | No | number |
| distance | query | Distance in meters - if specified, lat and lon are required | No | number |
| last | query | How far back to search in seconds. Defaults to 24hrs | No | number |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Returns a dictionary keyed by serial number of a dictionary of times with SondeHub Telemetry values | [sonde_query_results_format](#sonde_query_results_format) |

### /sonde/{serial}

#### GET
##### Summary

Gets telemetry data from sondes

##### Description

Gets telemetry data for a sonde

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| serial | path | Serial number of the radio sonde to receive | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Returns a dictionary keyed by serial number of a dictionary of times with SondeHub Telemetry values | [ [telemetry_format](#telemetry_format) ] |

### /listeners

#### GET
##### Summary

Gets a list of stations that have reported a radiosonde in the last 3 days. Used as a legacy endpoint for sondehub.org

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | List of stations receiving radiosonde data | [ object ] |

#### PUT
##### Summary

Allows a station to upload their station information to the SondeHub database, for display on the SondeHub Tracker map. This endpoint can also be used to upload chase-car positions by setting the "mobile" setting to True

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body |  | Yes | [listener](#listener) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | Telemetry logged |

### /sondes/websocket

#### GET
##### Description

Gets a presigned URL for using to connect to the MQTT websocket endpoint

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | A presigned URL for connecting to a websocket MQTT feed. |

### /predictions

#### GET
##### Description

radiosonde landing predictions

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| vehicles | query |  | No | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Prediction results | [predictions](#predictions) |

### /datanew

#### GET
##### Description

Legacy endpoint that is utilized to make sondehub ui work

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| type | query |  | Yes | string |
| max_positions | query |  | No | number |
| mode | query | duration to query | No | string |
| vehicles | query | only supports either none, or a single serial number | No | string |
| position_id | query |  | No | dateTime |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | Results compatiable with sondehub ui | object |

### Models

#### sonde_query_results_format

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| serial | object |  | No |

#### telemetry_format

Open telementry format

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| software_name | string | Name of the decoding software e.g. 'radiosonde_auto_rx', 'dxlAPRS', 'RS41Tracker'  | Yes |
| software_version | string | Version of the decoding software e.g. '1.4.0', '20210115'  | Yes |
| uploader_callsign | string | Callsign of the uploader Arbitrary string. Uploader position information and other metadata will be handled separately, but will need to match this callsign to enable calculation of listener statistics.  | Yes |
| time_received | dateTime | The time the telemetry packet was received. UTC time in YYYY-MM-DDTHH:MM:SS.SSSSSSZ format.  | Yes |
| manufacturer | string | _Enum:_ `"Vaisala"`, `"Graw"`, `"Meteomodem"`, `"Intermet Systems"`, `"Lockheed Martin"`, `"Meteo-Radiy"` | Yes |
| type | string | _Enum:_ `"RS41"`, `"DFM"`, `"M10"`, `"M20"`, `"iMet-4"`, `"iMet-54"`, `"LMS6-400"`, `"LMS6-1680"`, `"MRZ"` | Yes |
| serial | string | Radiosonde Serial Number. Where possible this should be in the format which matches the sticker/label on the radiosonde itself iMet-1/iMet-4 sondes do not provide a serial number, and so auto_rx [generates](https://github.com/projecthorus/radiosonde_auto_rx/wiki/Model-Specific-Notes#intermet-imet-1--imet-4) a serial number based on launch time and transmit frequency. DFM sondes do not regularly transmit their serial number, and so data from these sondes should not be uploaded before the serial number is known.  | Yes |
| frame | number (integer) | Frame Number, ideally unique over the entire flight.  | Yes |
| datetime | dateTime | Date/Time from the sonde's GPS, provided in YYYY-MM-DDTHH:MM:SS.SSSSSSZ format Some sondes (e.g. iMet, LMS6) do not provide the date portion of the timestamp. In this situation, the date portion should be added on by the receiver. An example of how to handle this problem is [available here](https://github.com/projecthorus/radiosonde_auto_rx/blob/master/auto_rx/autorx/sonde_specific.py#L13).  | Yes |
| lat | double | Latitude (decimal degrees) | Yes |
| lon | double | Longitude (decimal degrees) | Yes |
| alt | double | Altitude (metres) | Yes |
| subtype | string | Detailed Radiosonde Model Type<br>_Enum:_ `"RS41-SG"`, `"RS41-SGP"`, `"RS41-SGM"`, `"DFM06"`, `"DFM09"`, `"DFM09P"`, `"DFM17"`, `"M10"`, `"M20"`, `"MRZ-H1"` | No |
| frequency | float | Transmit frequency of the radiosonde in MHz. | No |
| temp | float | Measured Temperature (deg C) | No |
| humidity | float | Measured Relative Humidity (%) | No |
| vel_h | float | Horizontal Velocity (m/s) | No |
| vel_v | float | Horizontal Velocity (m/s) | No |
| pressure | float | Measured Pressure (hPa) | No |
| heading | float | Heading (degrees True) | No |
| batt | float | Battery Voltage (volts) | No |
| sats | number (integer) | Number of SVs used in position solution | No |
| xdata | string (ascii hex) | Auxiliary Data (e.g Ozone data) as a hexadecimal string. | No |
| snr | float | Signal-to-Noise ratio of the received signal, in dB | No |
| rssi | float | Received-Signal-Strength-Indication of the radiosonde signal, nominally in dBm | No |
| uploader_position | [ double ] | Station position, as a list [lat, lon, alt] | No |
| uploader_antenna | string |  | No |

#### listener

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| software_name | string | Software Name, # e.g. radiosonde_auto_rx | No |
| software_version | string | Software version number,  e.g. 1.5.1 | No |
| uploader_callsign | string | Uploader's callsign, # e.g. CHANGEME_AUTO_RX | No |
| uploader_position | [ double ] | Station position, as a list [lat, lon, alt] Note: This may be set to null, which will result in the station position not appearing on the map. | No |
| uploader_antenna | string | Uploader's antenna description | No |
| uploader_contact_email | string | user_contact_email@host.com, # Optional contact e-mail, to assist SondeHub admins in resolving faults. | No |
| mobile | boolean | Set to true to appear as a chase-car on the tracker map. | No |

#### predictions

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| predictions | array |  |  |