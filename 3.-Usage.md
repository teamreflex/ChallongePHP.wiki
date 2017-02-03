First you need an API key from [Challonge](http://api.challonge.com/v1). Store this in a configuration file, environment file or whatever you use, so it doesn't get committed and exposed.

`$challonge = new Challonge('apikey');`

Instantiation doesn't make any requests, so you don't need to cache this. Now you're ready to use the library.