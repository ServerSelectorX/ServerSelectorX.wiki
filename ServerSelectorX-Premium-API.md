# This wiki page is outdated and should not be used until it is updated


# API
GET request to `http://hostname:port/`. Returns a json object with all placeholders and more info about SSX.

# Configuration
GET request to `http://hostname:port/config`. Returns configuration files as very long yaml strings in json format. 
```json
{
  "global" : "global.yml file contents",
  "servers" : "servers.yml file contents",
  "menu" : {
    "default" : "menu/default.yml file contents",
    "staff" : "menu/staff.yml file contents",
  }
}
```

# Connector
SSX-Connector makes a post request to `http://hostname:port/` with the following parameters:
* key
* data
* player_data (optional)

## Key
The key entered in servers.yml. Used for server identification and authentication.

## Data
Placeholders in json format:
```json
{
  "online" : 2,
  "whitelisted" : true,
  "otherplaceholder" : "value"
}
```

## Player data (2.0.0-rc3+)
Optional. Player specific placeholders. Not yet sent by the current version of SSX-Connector. For example:
```
{
  "_uuid" : "09948878-fe20-44e3-a072-42c39869dd1f",
  "playtime" : "2 hours 3 minutes",
  "last-location" : "(235, 75, 1298)"
}