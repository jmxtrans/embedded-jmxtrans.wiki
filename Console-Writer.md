Send metrics to a `stdout`.

* Source: [ConsoleWriter.java](https://github.com/jmxtrans/embedded-jmxtrans/blob/master/src/main/java/org/jmxtrans/embedded/output/ConsoleWriter.java), [javadoc](http://jmxtrans.github.com/embedded-jmxtrans/apidocs/index.html?org/jmxtrans/embedded/output/ConsoleWriter.html)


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

Graphite's [Carbon Plan Text protocol](http://graphite.readthedocs.org/en/0.9.10/feeding-carbon.html#the-plaintext-protocol).

Format:
```
result.name<space>value<space>epoch-in-seconds
```

Sample output:
```
jvm.os.OpenFileDescriptorCount 96 1356910785
```