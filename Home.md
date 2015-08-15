### Welcome to **mod_spotify** for [Corona SDK](http://coronalabs.com).

___A package for authentication and access to the Spotify Web API for use with Corona SDK.___

The package contains two modules, one for the OAuth workflow, and the other is a __"request"__ module to call the __Spotify__ API. These modules reside in the __spotify__ folder and should be left in that directory.

Don't forget to add the __Spotify__ modules to your project:

```lua
local spotifyAuth = require('spotify.spotify_auth')
local spotifyApi = require('spotify.spotify_api')
```

