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

## Output

CSV, specifically [SuperCSV's Excel Preference](http://supercsv.sourceforge.net/apidocs/org/supercsv/prefs/CsvPreference.html#EXCEL_PREFERENCE) csv format.

Format:
```
time, result1.name, result2.name, result3.name, ..., resultn.name
epoch-in-seconds, result1.value, result2.value, result3.value, ..., resultn.value
```

Sample output:
```
time,jvm.memory.NonHeapMemoryUsage.committed,jvm.memory.NonHeapMemoryUsage.used,jvm.memory.HeapMemoryUsage.committed,jvm.memory.HeapMemoryUsage.used
1379970971,75628544,68513144,687734784,103791112
1379971001,75628544,68652896,687734784,161952032
1379971031,75628544,68992112,687734784,171161296
1379971061,75628544,68992112,687734784,173209120
1379971091,75628544,69045808,687734784,175256944
1379971105,75628544,69055536,687734784,195462800
1379971105,75694080,69118464,687734784,197508960
```