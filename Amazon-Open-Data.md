# WIP
 - replace {BUCKET} with actual bucket


Background
==
Sondehub.org aggregates telemetry data that is uploaded from community run radiosonde receive stations (mostly radiosonde_auto_rx) which captures weather balloon telemetry. Weather balloons are launched from numerous weather organisations around the world and the data is used to build upper atmosphere weather models. The goal of SondeHub is collect the data in a central location to allow organisations to develop their own models and forecasting.

Balloons are typically launched at 1115 and 2315 UTC other some out of schedule launches do occur when data about particular storm fronts are required or experiments like Ozone monitoring are launched (see `xdata` field). The balloons typically reach altitudes of 25,000m and report back GPS location, datetime, temperature, humidity back to ground stations. The location data is used to calculate wind speeds at specific altitudes.

Data Access
==
Data is stored Amazon S3 and can be access by using AWS S3 tools. Alternatively basic access is available using our Python SDK. Sonde data is uploaded as soon as we receive it.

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
aws s3 cp -r s3://{BUCKET}/serial/{serial}/ /tmp/sonde_data
```

Data Types and Structure
==
Frames are uploaded as JSON files in the S3 bucket as they are received by our servers. They are uploaded in [Universal Sonde Telemetry Format](https://github.com/projecthorus/radiosonde_auto_rx/wiki/Suggested-Universal-Sonde-Telemetry-Format) and are indexed by datetime. No filter, or modification of the frames has occurred at this point and it's the users responsibility to check all required fields are acceptable for your use case.

### Data Types
### Data Structure
### Universal Telemetry Format
### XDATA