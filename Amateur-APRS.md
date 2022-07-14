An APRS-IS gateway is monitoring for any position reports using the Balloon Symbol (Primary Symbol Table, 'O'). Provided your packets don't get filtered they should appear on amateur.sondehub.org.

# Filters
The exact filters can be found here: https://github.com/projecthorus/sondehub-aprs-gateway/blob/main/sondehub_aprs_gw/__init__.py#L55
If these need to be changed or updated contact us!

The filters at time of writing are:
* The 'Balloon' symbol is used (Primary Symbol table, 'O').
* Not SondeMonitor 
* Not anytone radios
* Not APRSDroid
* Does not contain SONDEGATE in path
* Does not contain SondeID in comment
* Does not contain Ozonesonde in comment
* Does not contain Recupero Radiosonde in comment
* Does not have a callsign starting with 'WIDE'