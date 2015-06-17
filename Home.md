Welcome to the product-monitor wiki!

## Creating a server instance
The bare minimum to spin up a new server is:
```js
var monitor = require('./lib/product-monitor');
var server = monitor();
```

However, at the time of writing, the `example-monitor` project comes with following contents:
```js
var monitor = require('product-monitor');

/* To use a custom config, loaded from a file, you could try:
  var defaultConfig = {};
  var customConfig = lazyLoad.json('myConfig.json', defaultConfig);
  var server = monitor(customConfig);
*/

var optionalServerConfig = {
  "productInformation": {
    "title": "Example Monitor"
  }
};

var server = monitor(optionalServerConfig);
```
This is to give the user some clue out the box about how you might configure a basic server.

As you can hopefully see, an `optionalServerConfig` object is passed in to the server. This is your opportunity to pass in custom values to tweak how the server works. This object will also be passed to any custom API endpoints you might have created, so is a good way to control custom libraries in a reusable way.

## Configuration
The [default configuration](https://github.com/johnbeech/product-monitor/blob/master/lib/monitor/defaultConfig.js) for the server is:
```js
var defaultConfig = {
  "serverPort": 8080,
  "modulePath": "node_modules/product-monitor/monitoring",
  "userContentPath": "monitoring",
  "apiCache": {
      debug: false,
      enabled: true,
      defaultDuration: 3600000 // in ms, 3600 seconds, 1 hour
   },
  "octoCredits": {
    "accessToken": false
  },
  "productInformation": {
    "title": "Product Monitor"
  }
};
```

Lets break that down a bit...

### Server Port
* `serverPort` - default `8080`

The port, that the server, is run on. Passed directly to the Express server object when calling `listen()`.

### Module Path
* `modulePath` - default `"node_modules/product-monitor/monitoring"`

The location of the `product-monitor` npm package. You should never need to change this, but if you do, this is the value to switch. In the [development version of server.js] this value is overriden to `monitoring` to indicate that all the files for the server are local to the root of the server.

### User Content Path
* `userContentPath` - default `"monitoring"`

The location to look at for user content, this is the base directory for the `api/` and `content/` folders, which are automatically scanned for files when the server is started up.

### API Cache Config
* `debug` - default `false`
* `enabled` - default `true`
* `defaultDuration` - default `3600000 // in ms, 3600 seconds, 1 hour`

Default duration can be overridden by individual APIs by setting `instance.cacheDuration` to a string in the form `[length] [unit]`, for example "30 seconds", "10 minutes", "1 hour", "1 day", etc. 

This is the universal caching for all registered `/api/` endpoints.
The caching middleware used is:
* https://www.npmjs.com/package/apicache

The cache is an in-memory cache and will be cleared if you restart the server.

### Octo Credits
* `octoCredits` - default `{"accessToken": false}`

The github oAuth access token for octo-credits to use when talking to github. This is required if you want octo-credits to talk to private github repositories. For public repos, the value can be left as `false`.

### Product Information
* `productInformation` - default `{"title": "Product Monitor"}`

The title used by the `<product-title></product-title>` component, used by the `<navigation></navigation>` component. `<product-title></product-title>` can be used anywhere in your HTML content, and will be sourced from the value set at configuration time.

### Custom Values
Use this config object to pass values directly to your custom `/api/endpointPaths` - each endpoint should be defined with an `instance.configure = function(config) { }` property - the value of `config` in this example is the same data passed into your server at start-up.

Please make use of this facility to pass in secure keys or other modular data that you might need to configure reusable data endpoints. The `octoCredits` block is a good example of this.
