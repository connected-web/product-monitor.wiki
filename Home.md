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
  "statusCacheTimeInSeconds": 300,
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

### Status Cache Time in Seconds
* **Warning** : will be deprecated soon
* statusCacheTimeInSeconds - default `300`

The amount of time to hold status checks in memory, preventing the server from becoming too spammy to external servers. This value will be deprecated when universal caching is introduced to all `/api/` endpoints. 

### Octo Credits
* `octoCredits` - default `{"accessToken": false}`

The github oAuth access token for octo-credits to use when talking to github. This is required if you want octo-credits to talk to private github repositories. For public repos, the value can be left as `false`.

### Product Information
* `productInformation` - default `{"title": "Product Monitor"}`

The title used by the `<product-title></product-title>` component, used by the `<navigation></navigation>` component. `<product-title></product-title>` can be used anywhere in your HTML content, and will be sourced from the value set at configuration time.
