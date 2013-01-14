Send metrics to a [SLF4J](http://www.slf4j.org/) appender.

* Source: [Slf4jWriter.java](https://github.com/jmxtrans/embedded-jmxtrans/blob/master/src/main/java/org/jmxtrans/embedded/output/Slf4jWriter.java), [javadoc](http://jmxtrans.github.com/embedded-jmxtrans/apidocs/index.html?org/jmxtrans/embedded/output/Slf4jWriter.html)


## Settings
 * `logger`: Name of the logger. Optional, default value: `org.jmxtrans.embedded.output.Slf4jWriter`

## Sample configuration
```json
"outputWriters": [
  {
    "@class": "org.jmxtrans.embedded.output.Slf4jWriter",
    "settings": {
      "logger": "perfs"
    }
  }
]
```

## Output

Graphite's [Carbon Plan Text protocol](http://graphite.readthedocs.org/en/0.9.10/feeding-carbon.html#the-plaintext-protocol).

Format:
```
result.name<space>value<space>epoch-in-seconds
```

Sample output:
```
00:39:45.971 [main] INFO  org.jmxtrans.embedded.output.Slf4jWriter - jvm.os.OpenFileDescriptorCount 96 1356910785
```