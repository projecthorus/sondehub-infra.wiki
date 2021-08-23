We check telemetry from all clients submitting data to SondeHub. Sometimes these checks cause false positives (usually when reception is poor, GPS signal is poor or there is multiple radiosondes on the same frequency). If error messages are occurring often then there is no reason to worry.

# z-check

Frames are compared to each other and we will mark outlier frames as bad using a basic [z-score](https://en.wikipedia.org/wiki/Standard_score) check. This check will fail if the radiosonde travels too far compared to other frames. This check generates a lot of false positives so it's fine to ignore in most cases. We often see this check failing when decoding DFM, RS92 radiosondes or when GPS jammers are used or when two radiosondes are on the same frequency.

# Lat/Lng = 0.0

If the lat and lng are exactly 0 we assume a decoder issue has occurred and the location is invalid

# Altitude = 0

If the altitude is exactly 0 then we assume something bad has happened in the decoder. This is only triggered if the altitude is exactly 0. Slight above and below won't trigger this.

# Sats < 4

If the sats are less 4 then we can assume that the radiosonde doesn't have a 3D fix and shouldn't be trusted.

# Datetime

We only accept telemetry that has been seen within 48 hours

# Serial number

We confirm that the serial number is valid for the type of radiosonde.

