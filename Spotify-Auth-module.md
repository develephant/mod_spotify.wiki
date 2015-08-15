## spotify_auth module
`spotify_auth.lua`

The __Spotify__ API uses __OAuth2__ for authentication, which means that the user must manually "whitelist" your application. This usually requires a visit to a web page for the user to log into the service and accept any special options your app requires (see 'scope' below).

The entire process is handled by the __spotify_auth__ module. Leaving you (hopefully) with a user confirmed access token, which is then sent with each API request behind the scenes.

To start the OAuth workflow, which should happen towards the start of your app:

Set up a callback for the authorization
```lua
--hold the api instance
local spotify
-- Set up the callback
local function callback( table_result )
  if table_result.error then --error
    print('error', table_result.error)
  elseif table_result.token then --success
    --store the access token
    self.access_token = table_result.token
    --initialize the spotify_api
    --module with the access token.
    spotify = spotifyApi:init( self.access_token )
  end
end
```

### Visualizing the output

You can pass `true` along with the `access_token` to enable auto table printing in the terminal, as the requests resolve.

```lua
-- Turn on auto output logging
spotify = spotifyApi:init( self.access_token, true )
```
You can also use the built-in command `dump` to manually output a table.

```lua
spotify.dump( api_tbl_data ) --prints to the terminal
```

### Running the OAuth prompt

Prompt the user for the confirmation using
an options table with some specific keys.
```lua
local options =
{
  client_id = 'YOUR_SPOTIFY_APP_CLIENT_ID',
  scope = 'user-library-read user-read-email'
  callback = callback
}

spotifyAuth:prompt( options )
```

> __Make sure to read up on the [scoping options here](https://developer.spotify.com/web-api/using-scopes/). Scroll down a bit to the Scope list on the page.__

### Spotify Auth methods

#### spotifyAuth:prompt( options )

> Prompt for confirmation. Returns access token, or error.

_Options table keys_

* client_id (required)
* scope
* show_dialog
* callback (required)

---
