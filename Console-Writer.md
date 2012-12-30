Send metrics to a `stdout`.

* Source: [GraphiteWriter.java](https://github.com/cyrille-leclerc/jmxexporter/blob/master/src/main/java/org/jmxexporter/output/ConsoleWriter.java), [javadoc](http://cyrille-leclerc.github.com/jmxexporter/apidocs/index.html?org/jmxexporter/output/ConsoleWriter.html)


## Settings
 * No settings available

## Sample configuration
```json
"outputWriters": [
  {
    "@class": "org.jmxexporter.output.ConsoleWriter"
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
jvm.os.OpenFileDescriptorCount	1356910785672	96 
```