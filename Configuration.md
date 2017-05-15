qwoti's configuration is done in a simple JSON file. It contains a per-network configuration (each network has its own object as part of the `networks` object) and some global settings that apply to every network the bot is connected to or are independent of networks.

# global settings
As of now there are few global settings, but these ~~might be~~ are important for some modules.
```javascript
"dbfile": "qwoti.db", // sqlite database file to be used by modules (so far, only the quotes module uses this)
"whoiscache": 360, // maximum time to cache WHOIS data of a user (in minutes)
"httpPort": 8080, // port of the http server that is run by qwoti
"api_keys": { // API keys to be used when needed
    "lastfm": "...",
    "imgur": "..."
},
```
Most of these are pretty self-explanatory.
* the database file will (or should, if already existing) be placed in a subdirectory named `db` relative to the location qwoti is run from
* whois cache: since WHOIS requests are very expensive in terms of time, their data is cached the first time a user gets WHOIS'ed - usually, these details don't change often, so a high value will probably work fine
* http port: qwoti runs a small web server that can be used to create an API (or just anything else, you do it!) - this is the port it's listening on
* API keys: some modules (lastfm, urltitle …) use API requests to retrieve information from other services, this is where to store the access keys