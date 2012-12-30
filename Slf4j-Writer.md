Send metrics to a [SLF4J](http://www.slf4j.org/) appender.

* Source [GraphiteWriter.java](https://github.com/cyrille-leclerc/jmxexporter/blob/master/src/main/java/org/jmxexporter/output/Slf4jWriter.java) [javadoc](http://cyrille-leclerc.github.com/jmxexporter/apidocs/index.html?org/jmxexporter/output/Slf4jWriter.html)


## Settings
 * `logger`: Name of the logger. Optional, default value: `org.jmxexporter.output.Slf4jWriter`

## Sample configuration
```json
"outputWriters": [
  {
    "@class": "org.jmxexporter.output.Slf4jWriter",
    "settings": {
      "logger": "perfs"
    }
  }
]
```

## Output

Format:
```
result.name<tab>epoch-in-millis<tab>value
```

Sample output:
```
00:39:45.971 [main] INFO  org.jmxexporter.output.Slf4jWriter - jvm.os.OpenFileDescriptorCount	1356910785672	96 
```