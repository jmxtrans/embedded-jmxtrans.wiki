Output the results of a **single query only** to a csv file.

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