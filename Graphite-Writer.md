Send metrics to a Graphite.

## Settings
 * `host`: hostname or ip address of the Graphite server. Mandatory
 * `port`: listen port for the TCP Plain Text Protocol of the Graphite server. Optional, default value: `2003`.
 * `namePrefix`: prefix append to the metrics name. Optional, default value: `servers.#hostname#.`.

## Sample configuration
```json
"outputWriters": [
  {
    "@class": "org.jmxexporter.output.GraphiteWriter",
    "settings": {
      "host": "${graphite.host:localhost}",
      "port": "${graphite.port:2003}",
      "namePrefix: "${graphite.namePrefix:servers.#hostname#.}"
    }
  }
]
````