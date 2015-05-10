Send metrics to a [Graphite](http://graphite.wikidot.com/) server.

* Source: [GraphiteWriter.java](https://github.com/jmxtrans/embedded-jmxtrans/blob/master/src/main/java/org/jmxtrans/embedded/output/GraphiteWriter.java), [javadoc](http://jmxtrans.github.com/embedded-jmxtrans/apidocs/index.html?org/jmxtrans/embedded/output/GraphiteWriter.html)
* The Graphite Writer uses the [Carbon Plan Text protocol](http://graphite.readthedocs.org/en/0.9.10/feeding-carbon.html#the-plaintext-protocol) over TCP/IP

## Settings
 * `host`: hostname or ip address of the Graphite server. Mandatory.
 * `port`: listen port for the TCP Carbon Plain Text Protocol of the Graphite server. Optional, default value: `2003`.
 * `namePrefix`: prefix append to the metrics name. Optional, default value: `servers.#hostname#.`.
 * `enabled`: flag to enable/disable the writer. Optional, default value: `true`.
 * `protocol`: protocol used to send data. Optional, possible values: `TCP`/`UDP`, default value: `TCP`.

## Sample configuration
```json
"outputWriters": [
  {
    "@class": "org.jmxtrans.embedded.output.GraphiteWriter",
    "settings": {
      "host": "${graphite.host:localhost}",
      "port": "${graphite.port:2003}",
      "namePrefix": "${graphite.namePrefix:servers.#hostname#.}",
      "enabled": "${graphite.enabled:true}",
      "protocol": "${graphite.protocol:TCP}"
    }
  }
]
````

## Hosted Graphite Configuration

![Hosted Graphite Logo](img/hosted-graphite-logo.png)

EmbeddedJmxTrans works well with cloud based monitoring solutions like [Hosted Graphite](http://www.hostedgraphite.com/). 

You just have to prefix your metrics name by your Hosted Graphite API Key available on you Hosted Graphite [Account page](http://www.hostedgraphite.com/accounts/profile/#apikey).

Sample configuration:

```json
"outputWriters": [
  {
    "@class": "org.jmxtrans.embedded.output.GraphiteWriter",
    "settings": {
      "host": "carbon.hostedgraphite.com",
      "port": 2003,
      "namePrefix: "<<YOUR-API-KEY>>.servers.#hostname#."
    }
  }
]
````

Hosted Graphite API Key available on you Hosted Graphite [Account page](http://www.hostedgraphite.com/accounts/profile/#apikey)

![Hosted Graphite Account Page - API Key](img/hosted-graphite-account-api-key.png)