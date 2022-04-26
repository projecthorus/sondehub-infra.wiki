Updating sites list:
## Generate station list
```
curl https://raw.githubusercontent.com/projecthorus/sondehub-tracker/master/launchSites.json | \
jq -rc '.[] |
{
    station: .station,
    rs_types: .rs_types,
    position: [.lon, .lat],
    alt: .alt ,
    station_name: .station_name,
    times:  .times,
    burst_altitude: .burst_altitude,
    burst_samples: .burst_samples,
    burst_std: .burst_std,
    descent_rate: .descent_rate,
    descent_samples: .descent_samples,
    descent_std: .descent_std
} | del(..|nulls) | {"index":{}},.' | pbcopy
```
## in ElasticSearch
```
POST sites/_delete_by_query
{
    "query" : { 
        "match_all" : {}
    }
}
PUT sites/_bulk
{"index":{}}
{"station":"01010","position":[]....}
{"index":{}}
{"station":"02000","position":[]....}
```