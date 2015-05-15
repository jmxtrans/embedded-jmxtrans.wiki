Send metrics to a [StatsD](https://github.com/etsy/statsd) daemon.

* Source: [StatsDWriter.java](https://github.com/jmxtrans/embedded-jmxtrans/blob/master/src/main/java/org/jmxtrans/embedded/output/StatsDWriter.java), [javadoc](http://www.jmxtrans.org/embedded-jmxtrans/apidocs/index.html?org/jmxtrans/embedded/output/StatsDWriter.html)

## Settings
 * `host`: hostname or ip address of the StatsD daemon. Mandatory.
 * `port`: listen port of the StatsD daemon.
 * `namePrefix`: prefix append to the metrics name. Optional, default value: `servers.#escaped_hostname#.`.
 * `enabled`: flag to enable/disable the writer. Optional, default value: `true`.

## Sample configuration
```json
{
  "outputWriters": [
    {
      "@class": "org.jmxtrans.embedded.output.StatsDWriter",
      "settings": {
        "host": "${statsd.host:localhost}",
        "port": "${statsd.port:8125}"
      }
    }
  ]
}
]
````