# You've been rate limited!
If you're found your way to this page via a SondeHub API call (e.g. https://api.v2.sondehub.org ) then it likely means that you've been rate limited.

In most cases, rate limiting will be removed after 10 minutes. Go have a coffee and then try again!

In some cases of significant API abuse, we may block IP addresses, subnets, or user-agents. In these cases we will return a HTTP 403 Forbidden code. If you think this has happened to you, please contact us at support@sondehub.org


## Why are we rate limiting API calls?
Mainly because the increased API usage due to LLM-generated software is driving up our costs. We are a community supported project (primarily via our [Patreon](http://sondehub.org/go/patreon)), however our monthly costs are now higher than the donations we receive.

In the second half of 2026, we started to see a significant increase in API calls and outbound traffic (above our usual usage increase over time). As an example, our outbound API traffic (not including websockets, or S3 access) increased from 30GB/day in May, to 70GB/day in November. 

With further investigation, we found that much of this was from LLM-generated software incorrectly using our APIs. Some examples of what we have seen include:
* Regular polling of APIs (sometimes at absurd update rates), even though we [explicitly state](https://github.com/projecthorus/sondehub-infra/wiki/API-(Beta)#important---do-not-regularly-poll-these-apis) not to do this.
* Queries for radiosondes that don't exist.
* Large-scale scraping of our S3 bucket, in ways that add to our costs.
* Hundreds of simultaneous connections to our websockets feed.

Rate limiting of API calls is one of our only options to reduce our costs right now. If the situation doesn't improve then we may be forced to move to even more restrictive approaches like requiring API keys.

Unfortunately the way rate limiting had to be implemented means that regular users of the SondeHub-Tracker may end up being affected. We're hoping these situations are few, but if you do have issues please let us know.

You can read more about the problems we have been facing here:
* https://sprocketfox.io/xssfox/2026/12/02/sondehub-llms/

