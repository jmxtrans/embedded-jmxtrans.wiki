Send metrics to a [Graphite](http://graphite.wikidot.com/) server.

* Source: [GraphitePickleWriter.java](https://github.com/jmxtrans/embedded-jmxtrans/blob/master/src/main/java/org/jmxtrans/embedded/output/GraphitePickleWriter.java), [javadoc](http://jmxtrans.github.com/embedded-jmxtrans/apidocs/index.html?org/jmxtrans/embedded/output/GraphitePickleWriter.html)
* The Graphite Pickle Writer uses the optimised [Carbon Pickle protocol](http://graphite.readthedocs.org/en/0.9.10/feeding-carbon.html#the-pickle-protocol) over TCP/IP. This protocol relies on [Python Pickle Serialisation](http://docs.python.org/2/library/pickle.html)

**NOTE: using the Graphite Pickle Writer require to add the [jython](http://www.jython.org/) library to the classpath of your application**.


## Settings
 * `host`: hostname or ip address of the Graphite server. Mandatory.
 * `port`: listen port for the TCP Carbon Pickle Protocol of the Graphite server. Optional, default value: `2004`.
 * `namePrefix`: prefix append to the metrics name. Optional, default value: `servers.#hostname#.`.
 * `enabled`: flag to enable/disable the writer. Optional, default value: `true`.

## Sample configuration
```json
"outputWriters": [
  {
    "@class": "org.jmxtrans.embedded.output.GraphitePickleWriter",
    "settings": {
      "host": "${graphite.host:localhost}",
      "port": "${graphite.port:2004}",
      "namePrefix": "${graphite.namePrefix:servers.#hostname#.}"
      "enabled": "${graphite.enabled:true}"
    }
  }
]
```

**Don't forget to add the jython library to your Maven pom.xml**

```xml
<project...>
    <dependencies>
        <dependency>
            <groupId>org.python</groupId>
            <artifactId>jython</artifactId>
            <version>2.5.3</version>
        </dependency>
    </dependencies>
</project>
```

## Hosted Graphite Configuration

![Hosted Graphite Logo](img/hosted-graphite-logo.png)

EmbeddedJmxTrans works well with cloud based monitoring solutions like [Hosted Graphite](http://www.hostedgraphite.com/). 

You just have to prefix your metrics name by your Hosted Graphite API Key available on you Hosted Graphite [Account page](http://www.hostedgraphite.com/accounts/profile/#apikey).

Sample configuration:

```json
"outputWriters": [
  {
    "@class": "org.jmxtrans.embedded.output.GraphitePickleWriter",
    "settings": {
      "host": "carbon.hostedgraphite.com",
      "port": 2004,
      "namePrefix: "<<YOUR-API-KEY>>.servers.#hostname#."
    }
  }
]
````

Hosted Graphite API Key available on you Hosted Graphite [Account page](http://www.hostedgraphite.com/accounts/profile/#apikey)

![Hosted Graphite Account Page - API Key](img/hosted-graphite-account-api-key.png)