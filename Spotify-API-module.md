## spotify_api module
`spotify_api.lua`


The __spotify_api__ module provides a method of calling the Web REST API. You can view the [__Spotify__ API docs](https://developer.spotify.com/web-api/endpoint-reference/) as a reference on putting together requests.

Search for an item [(doc source)](https://developer.spotify.com/web-api/search-item/)

```lua
local api_request =
{
  method = spotify.Get -- default, optional.
  path = 'search',
  params =
  {
    q = "A Tribe Called Quest",
    limit = 4,
    type = "track"
  },
  onResult = function( result_tbl )
    local media = result_tbl.items[1].images[1].url
  end
}
spotifyApi:request( api_request )
```

In the `api_request` above, the `method` key defaults to 'GET', so you can exclude it for any 'GET' requests (which is most). The `params` key will depend on each API function, and is a table of key/value pairs. See the [__Spotify Web API__ docs](https://developer.spotify.com/web-api/endpoint-reference/).

### Figuring out the `path` parameter

On the __Spotify__ [endpoint reference](https://developer.spotify.com/web-api/endpoint-reference/) page is a table of API actions. You can find the `method` from the __Method__ column. In the __Endpoint__ column is where you derive the `path` property for your request. As an example, the endpoints will look like so:

`/v1/browse/categories`

__For your request path you only need everything after the "v1/"__. So for the endpoint above, you would use as the `path` parameter:

`browse/categories`

### Building the `params` parameter

If you click on one of the doc links for an endpoint, you will be taken to a detail page that will commonly list additional query string modifiers you can add.

For example, the `browse/categories` options include `country`, `locale`, `limit`, etc. The query parameters vary for each endpoint.

> Though output in JSON, you can also view the expected response structure on the API detail pages.

To add parameters to the query string, just build up an associative table.

```lua
local query_params =
{
  limit = 10,
  country = US
}
```
If the key names are exotic in any way -- contain spaces or the like -- then put the key name in quotes, and some brackets.

```lua
local query_params =
{
  limit = 10,
  country = "US",
  ["exotic key!"] = spotify.encode("a value with spaces")
}
```

### Including data with 'POST' and 'PUT'

```lua
local req =
{
  path = 'browse/new-releases',
  body = '{"genre":"rock"}',
  method = spotify.Post
}
```

Any 'POST' or 'PUSH' actions take JSON data in the body. You can build these structures as tables first and then convert them.

```lua
local bt = { genre = "rock" }
local body = spotify.tbl2json( bt )
```
Some actions use both the `body` and `params`

```lua
local req =
{
  method = spotify.Put
  params = { username = "Martha" },
  body = spotify.tbl2json({ dogs = { 'Fred', 'Alice' }, reads = true })
}
```

> You must specify the http `method` in every case, except 'GET'.

### Setting up the `onResult` parameter

You need to set up a callback in `onResult` to retrieve any results.

```lua
local req =
{
  path = 'browse/new-releases',
  params = { limit = 1, country = 'US' },
  onResult = function( result_tbl )
    --output table to terminal
    spotify.dump( result_tbl )
  end
}
```

### Send the Spotify Web API request

The results will be returned to the `onResult` handler.

> __Results are always returned as Lua tables.__

```lua
spotify:request( req )
```

### Spotify API methods

#### spotify:request( req_tbl )

> Sends a request to Spotify

_Request table keys_

* path (required)
* method (required)
* params
* body
* onResult (required)

#### spotify.encode( url_str )

> URL encode a string (escape)

#### spotify.decode( enc_url )

> Decode a URL (unescape)

#### spotify.tbl2json( tbl )

> Converts a Lua table to JSON string

#### spotify.json2tbl( json_str )

> Converts JSON string to Lua table

#### spotify.dump( tbl )

> Outputs a table in the terminal

### Http method constants

#### spotify.Get

> GET

#### spotify.Post

> POST

#### spotify.Put

> PUT

#### spotify.Delete

> DELETE

You can use the `method` string in place of the constants in the request table.
