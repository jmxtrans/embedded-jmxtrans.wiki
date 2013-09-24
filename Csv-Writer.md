This output writer can ONLY be used on a per query basis, not in a global
output writer configuration because this aggregates all of the different
attributes returned by the query into a single line in a csv file, using the
name from the [QueryResult](https://github.com/jmxtrans/embedded-jmxtrans/blob/master/src/main/java/org/jmxtrans/embedded/QueryResult.java) as the value of the header.

The query can contain multiple MBeans by pattern matched ObjectName

* Source: [CsvWriter.java](https://github.com/jmxtrans/embedded-jmxtrans/blob/master/src/main/java/org/jmxtrans/embedded/output/CsvWriter.java)

## Settings
 * 'outputFile': The path to the csv file where the query result will be written to. Required.

## Sample configuration 
```json
   "queries": [
   {
      "outputWriters": [
        {
           "@class": "org.jmxtrans.embedded.output.CsvWriter",
           "settings": {
              "outputFile": "log/jmxlog.csv"
            }
        }
       ],
       "objectName": "java.lang:type=Memory",
       "resultAlias": "jvm.memory",
       "attributes": [
          {
             "name": "HeapMemoryUsage",
             "keys": ["committed", "used"]
          },
          {
             "name": "NonHeapMemoryUsage",
             "keys": ["committed", "used"]
          }
       ]
   }
 ]
```