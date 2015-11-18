With the vjs [config module](https://github.com/vigour-io/vjs/tree/develop/lib/config), you can make a service whose configuration lies in its package.json and can be modified with extra config files, environment variables, or command line arguments.

An [example service](https://github.com/vigour-io/service) has been made to showcase this capability and act as an example to follow in this regard. In particular, this page will look at how the service uses `config` to expose itself as a [module](https://github.com/vigour-io/service/blob/master/lib/index.js) and as an [executable](https://github.com/vigour-io/service/blob/master/bin/index.js).

## Module

```
var Config = require('vigour-js/lib/config')

module.exports = exports = Service

function Service (config) {
  if (!(config instanceof Config)) {
    config = new Config(config)
  }
  this.config = config
}

Service.prototype.start = function () {
  //
}
```

## Executable

```
#!/usr/bin/env node
'use strict'

var Config = require('vigour-js/lib/config')
var config = new Config()
var Service = require('../')

var service = new Service(config)
service.start()
```

## Usage

### Starting the service

- via the module
```
var instance = new Service(config)
instance.start()
```

- via the executable
```
service
```

### Configure the service

There are many ways to configure a service, all of which are described here and respect this order of priority
```
default values -> environment variables -> config files -> (instantiation parameters OR command line arguments)
```
where `->` means `is overridden by`

#### via Default values

Configure default values directly in the service's package ([an example](https://github.com/vigour-io/service/blob/master/package.json#L42))
```
"vigour": {
  "port": {
    "val": 8000
  }
}
```

#### via the Environment

Configure environment-specific values with environment variables simply by adding an `env` key in the config ([an example](https://github.com/vigour-io/service/blob/master/package.json#L50))
```
"startMessage": {
  "val": "starting dat service",
  "env": "SERVICE_START_MESSAGE"
}
```
When the service is launched, if the `SERVICE_START_MESSAGE` environment variable is set, the service's config will hold its value.

#### via Files

##### Replace config

You can completely ignore all other configuration and replace it with the data contained in one or many json files with the `configFiles` option.
```
service --configFiles fullConfig.json
```
```
service --configFiles '["halfConfig.json","otherHalf.json"]'
```
If multiple files are specified, they will be merged together, with precedence corresponding to the order in the array (values in `otherHalf.json` clobber the same values in `halfConfid.json`).

##### Add to config

You can also simply add or merge a few configuration properties contained in one or many json files with the `mergeFiles` option.
```
service --mergeFiles someAdditionalConfig.json
```
```
service --mergeFiles '["gitConfig.json","slackConfig.json"]'
```
If multiple files are specified, they will be merged together, with precedence corresponding to the order in the array (values in `gitConfig.json` clobber the same values in `slackConfig.json`).

#### via Instantiation

Configure the service by passing an object to its constructor ([an example](https://github.com/vigour-io/service/blob/master/test/node/index.js#L71))
```
var Service = require('../')
var instance = new Service({
  port: 8002
})
instance.start()
```

#### via Command Line Arguments
For top-level configuration properties, just prefix the property name with `--` and follow it up with the desired value ([an example](https://github.com/vigour-io/service/blob/master/package.json#L14)):
```
service --port 8002
```
For deeper properties, you can use dot notation ([an example](https://github.com/vigour-io/service/blob/master/package.json#L15))
```
service --deep.config.property Fantastic
```
You can also provide a JSON string and it will be merged into the config ([an example](https://github.com/vigour-io/service/blob/master/package.json#L16))
```
service --deep '{"config": {"property": "Excellent"}}'
```


### Getting the config inside the service

In every case, the service is provided a `Config` object in its constructor. This is a vjs observable, and therefore a [base](https://github.com/vigour-io/vjs/wiki/Base), so fetching the values is not exactly straightforward.

#### Strings, numbers, booleans

For regular simple types, get the value with `.val` ([an example](https://github.com/vigour-io/service/blob/master/lib/index.js#L14))
```
this.config.startMessage.val
```


#### Objects and arrays

For objects and arrays, `.val` will return Config object again. If you want a plain javascript object (or array), use `.plain()` ([an example](https://github.com/vigour-io/service/blob/master/lib/index.js#L23))
```
this.config.plain()
```