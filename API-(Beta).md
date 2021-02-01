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
