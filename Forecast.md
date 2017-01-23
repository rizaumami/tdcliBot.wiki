Returns forecast from [Dark Sky](https://darksky.net).

Command | Description
--------|-----------------
`!cast [area]` | Forecast for that [`area`].
`!weather [area]` | Forecast for that [`area`].

**Example**:  
`!cast jakarta`

***

Forecast plugin need The dark Sky Forecast API key. It's free for the first thousand API calls per day.  
- Get the key from https://darksky.net/dev
- Add the key by manually editing `bot/config.lua` or by issuing `!setkey forecast [forecast_key]` command.
