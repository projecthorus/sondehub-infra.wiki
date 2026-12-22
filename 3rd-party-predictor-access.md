## Why are we limiting access to the predictor?
Mainly because the increased API usage due to LLM-generated software is driving up our costs. We are a community supported project (primarily via our [Patreon](http://sondehub.org/go/patreon)), however our monthly costs are now higher than the donations we receive.

Predictions are very expensive for SondeHub to host as they are often uncachable and contain a lot of data. Often people are polling the predictor every minute to get the latest prediction.

In the second half of 2026, we started to see a significant increase in API calls and outbound traffic (above our usual usage increase over time). As an example, our outbound API traffic (not including websockets, or S3 access) increased from 30GB/day in May, to 70GB/day in November. 

With further investigation, we found that much of this was from LLM-generated software incorrectly using our APIs. Some examples of what we have seen include:
* Regular polling of APIs (sometimes at absurd update rates), even though we [explicitly state](https://github.com/projecthorus/sondehub-infra/wiki/API-(Beta)#important---do-not-regularly-poll-these-apis) not to do this.
* Queries for radiosondes that don't exist.
* Large-scale scraping of our S3 bucket, in ways that add to our costs.
* Hundreds of simultaneous connections to our websockets feed from the same IP address (one should be enough!).

You can read more about the problems we have been facing here:
* https://sprocketfox.io/xssfox/2026/12/02/sondehub-llms/

## What can I use instead?

### Websockets/MQTT Feed
Our [WebSockets](https://github.com/projecthorus/sondehub-infra/wiki/MQTT-Websockets) contains a live stream of predictions for radiosondes that SondeHub sees. You can subscribe to either all predictions or (preferably) specific serial numbers.

Predictions are run every 60 seconds for every live radiosonde, based on telemetry data we receive from contributors, and parameters from our [Launch site database](https://github.com/projecthorus/sondehub-infra/wiki/Sites) (or sensible defaults if we don't have any site information). 
For almost all live radiosonde tracking use-cases, the MQTT feed is an appropriate solution. 

The same MQTT feed can provide live predictions for amateur balloons, however for amateur balloons the prediction parameters are defined on a per-callsign basis, with parameters [submitted by the flight operator](https://github.com/projecthorus/sondehub-unified-tracker/wiki/Getting-your-Flight-on-the-Sondehub-Amateur-Tracker#flight-predictions).

### Running your own Tawhiri Instance
You can also [run your own Tawhiri instance](https://github.com/projecthorus/tawhiri-docker-compose) using the docker-compose files we have provided.

If you're looking to run predictions over a smaller geographical area, then using [cusf_predictor_wrapper](https://github.com/darksidelemm/cusf_predictor_wrapper) may be more suitable, as this will download smaller portions of the GFS models, and can also make use of the higher spatial and time resolution 0p25/1hr model. 

## Getting access to the predictor APIs / I was blocked by mistake.

If you:
- think your access has been removed by mistake
- you have a genuinely unique, interesting and open-source idea that requires the predictor 
- or if you are contributing to SondeHub's ongoing hosting costs (e.g. via our [Patreon](https://sondehub.org/go/patreon))

We may be able to arrange access. Contact us via email support@sondehub.org and provide your apps details, in particular:
- Your applications user-agent, or if it's a website, the domain name it is hosted on.
- The expected amount of API usage (e.g. number of API calls per day)
- If you are patreon member please provide your patreon member status and email/username details.