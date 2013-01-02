Send metrics to a `stdout`.

* Source: [ConsoleWriter.java](https://github.com/cyrille-leclerc/jmxexporter/blob/master/src/main/java/org/jmxtrans/embedded/output/ConsoleWriter.java), [javadoc](http://cyrille-leclerc.github.com/jmxexporter/apidocs/index.html?org/jmxtrans/embedded/output/ConsoleWriter.html)


## Settings
 * No settings available

## Sample configuration
```json
"outputWriters": [
  {
    "@class": "org.jmxtrans.embedded.output.ConsoleWriter"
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