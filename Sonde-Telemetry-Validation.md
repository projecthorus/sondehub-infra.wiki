Due to an increase in the number of new software uploading telemetry to SondeHub (mostly LLM-written), and wanting to avoid playing whack-a-mole as we find new software uploading invalid telemetry, we have decided to block new software types by default.

We ask that developers contact us, either via email (support@sondehub.org) or via our Discord ( https://sondehub.org/go/discord ) to coordinate testing and validation of the uploaded telemetry data.

Please read through the below to avoid wasting our time going through the same issues we've encountered numerous times. Also please don't just copy-and-paste LLM responses in emails to us - we want to talk to an actual person.

## Currently Allowed Software / Versions
The currently list of allowed software and versions is within [this YAML file](https://github.com/projecthorus/sondehub-infra/blob/main/lambda/software_versions.yaml) within the sondehub-infra repository. Some software may have specific minimum software versions required for some radiosonde types.

## Notes on LLM-written and Closed-Source Software
SondeHub and the wider radiosonde-hunting community is built around open-source software. We have fairly low tolerance for new developers essentially 'ripping off' the excellent reverse-engineering work done by the likes of rs1729 and claiming it's their own work (what else do you think your LLM was trained on?). We have even less tolerance when the result is kept closed-source, to the point that we will likely not be accepting any new submissions from closed-source software.

Instead, please consider integrating the known-good decoders rather than 'reimplementing' all new ones for no good reason. This saves us time when validating telemetry data as at least we have some level of trust that the data is good.

Also - _we are tired._

SondeHub is a hobby project for us, and it was meant to be fun. Recently we have had to spend much more time trying to deal with the fallout of more and more LLM generated software scraping our APIs without much thought, and often incorrectly, resulting in our operating costs going up and up. 

We get it - LLMs have made software development more accessible, and it's fun to throw together something that seems functional in a day or two. However, it's also increasing the burden on those that have to deal with the results of it. This is all quickly becoming less and less fun for us. 

It doesn't help when we receive entirely LLM-generated emails from people that have gone and and used an LLM to (re)implement yet another radiosonde decoder, and then the next day sent us telemetry samples that have clear problems that are already described on this page. We are running out of patience and time, and at some point we will likely end up just denying applications from LLM-generated software, unless it is wrapping known-good decoders.  

# Common Issues
The following sections describe the most common issues we have seen from radiosonde decoders. If you submit telemetry that has any of these problems, then we not be very inclined to help.

## Common Telemetry Problems

* Incorrect date/times, including:
  * Using local system time instead of the time transmitted by the radiosonde! Do not do this!!
  * Truncating or rounding of times to the nearest second - many radiosondes transmit fractional seconds, please include these to millisecond precision (e.g. 01.998)
  * For sonde types that only transmit HH:MM:SS, be careful of issues around addition of the date portion around a day boundary (00:00Z), especially if the sonde is sending GPS time. If the system time and UTC or GPS get of sync by even a few seconds, you can end up with invalid dates uploaded. Refer [here](https://github.com/projecthorus/radiosonde_auto_rx/blob/master/auto_rx/autorx/sonde_specific.py#L13) for an example of how to handle this situation.
  * GPS vs UTC time issues - the SondeHub convention is to use whatever time is provided by the sonde as-is, *unless* GPS leap second information is included in the telemetry. The rs1729 decoders also include a `ref_datetime` field indicating it the time is GPS or UTC. 
    * For example, most Vaisala RS41 sondes transmit GPS time (specifically, week number, and time-of-week in milliseconds, within frame type 0x7C) - this is uploaded to SondeHub without any conversion back to UTC, with `ref_datetime` indicated as `GPS`. 
    * For newer RS41s sending the combined 'POSDATETIME' frames (frame type 0x82), the time is supplied as UTC to 10ms precision, and should be sent as-is (e.g, as UTC), with `ref_datetime` set to `UTC`.

* Excessive floating point precision - we don't need full floating point accuracy! Have a look what other software produces and base the uploaded precision on that.

## Common Uploading Problems
* Excessive uploading of listener position - you only need to upload a stationary listener position every few hours. auto_rx defaults to every 6 hours! 
* Uploading telemetry one-packet-at-a-time - We ask that you queue up telemetry packets and upload as a Gzipped bundle at a minimum of every 15 seconds. For some radiosonde types (DFM, C50) we recommend that uploads occur every 30 seconds for our [z-check](https://github.com/projecthorus/sondehub-infra/wiki/DFM-radiosonde-above-1000-and-not-enough-data-to-perform-z-check) to work reliably.

# Getting JSON data to compare against
We recommend that while testing your new software, that you run 'known good' software such as [radiosonde_auto_rx](https://github.com/projecthorus/radiosonde_auto_rx/wiki) and compare the decoded data. If there's enough other receivers in your area decoding and uploading data, you may just be able to make use of data from the SondeHub database.

Once a sonde shows up on SondeHub, you can obtain the JSON data for each sonde at the api `https://api.v2.sondehub.org/sonde/serial_here` e.g. `https://api.v2.sondehub.org/sonde/X1234567`.

You can also look at the raw uploaded telemetry on the Grafana Radiosonde Dashboards. To access these, locate a radiosonde on Sondehub.org, then look for the 'Plots' button in the sonde information pane on the left of the map. On the dashboard, scroll down and look for the 'logs' pane. Note that this data leaves out 'hot' database after 3 days, and from then on you will need to use the API.

Compare your generated JSON against known-good decoders like radiosonde_auto_rx or rdzTTGOsonde. 

# Submitting Data for Validation
To make it easy for us to compare your data with other receivers, we ask that you receive as much of an actual radiosonde flight as you can (ideally at least 30 minutes of telemetry), and log every JSON object that would have been uploaded to SondeHub, to disk. One-line-per-object is ideal, but a list of objects is also fine.
We need samples of each radiosonde type you intend to support, and will only allow uploads for each type once samples have been provided and checked.

This can be submitted to us either on Discord, or via email. Once we've compared it against existing software, we'll allow your software to upload data into the SondeHub database for the radiosonde types we've received samples for.
