Configuration samples

# Configuration structure

Key configuration nodes are ```"queries"``` and ```"outputwriters"``` JSON nodes. ```"outputwriters"``` can be defined at the root level and at each query level.


 ```json
{
  "queries": [
    ...
  ],
  "outputWriters": [
    ...
  ],
  "queryIntervalInSeconds": 15,
  "numQueryThreads": 1,
  "exportIntervalInSeconds": 30
}
 ```


# Query configuration

## Simple mono-valued attribute query

 ```json
{
  "objectName": "java.lang:type=GarbageCollector,name=PS MarkSweep",
  "resultAlias": "jvm.gc.ps-marksweep",
  "attribute": "CollectionCount"
}
 ```

## Multi mono-valued attributes attribute query

 ```json
{
  "objectName": "java.lang:type=GarbageCollector,name=PS MarkSweep",
  "resultAlias": "jvm.gc.ps-marksweep",
  "attributes": ["CollectionCount", "CollectionTime"]
}
 ```

## Mono composite/multi-valued attribute query

 ```json
{
  "objectName": "java.lang:type=Memory",
  "resultAlias": "jvm.memory",
  "attribute":
    {
      "name": "HeapMemoryUsage",
      "keys": ["committed", "init", "max", "used"]
    }
}
 ```

## Multi composite/multi-valued-attribute query

 ```json
{
  "objectName": "java.lang:type=Memory",
  "resultAlias": "jvm.memory",
  "attributes": [
    {
      "name": "HeapMemoryUsage",
      "keys": ["committed", "init", "max", "used"]
    },
    {
      "name": "NonHeapMemoryUsage",
      "keys": ["committed", "init", "max", "used"]
    }
  ]
}
 ```

# Output Writer Configuration

## Graphite configuration

 ```json
{
  "@class": "org.jmxexporter.output.GraphiteWriter",
  "settings": {
    "host": "${graphite.host:localhost}",
    "port": "${graphite.port:2003}"
  }
}
 ```
Note: this sample uses environment variables with the ```{prop-name[:default-value]}``` syntax. The default-value is optional, an exception is raised if the environment variable is not found.

Environment variables are looked-up :

1. JVM system properties (```System.getProperty("graphite.host")```)
1. JVM environment variables (```System.getenv("graphite.host")```)
1. JVM environment variables after a "to-upper-case + dot-to-underscore" transformation (```System.getenv("GRAPHITE_HOST")```)

# JMX Exporter expression language

## Environment variables / property placeholders

JMX Exporter supports environment variables with the ```{prop-name[:default-value]}``` syntax. 

The default-value is optional. An exception is raised if no default value is defined and the environment variable is not found.

Environment variables are looked-up in the following order:

1. JVM system properties (```System.getProperty("graphite.host")```)
1. JVM environment variables (```System.getenv("graphite.host")```)
1. JVM environment variables after a "to-upper-case + dot-to-underscore" transformation (```System.getenv("GRAPHITE_HOST")```)

## JMX ObjectName based variables

Query result aliase support usage of ObjectName properties with the ```%myproperty%``` syntax.

ObjectName property values are escaped with the following rules:

* If a value of a property is escaped with double quotes (see ```ObjectName.quote(value)```), the double quotes are removed from the JMX Exporter resolved value (e.g. if ```"mydatasource"``` -> ```mydatasource```).
* Non alpha-numeric letters are replaced by underscore: ```'_'``` (e.g. ```jdbc/my-datasource``` -> ```jdbc_my_datasource```).

### Sample

Configuration:

```json
{
   "objectName": "Catalina:type=Resource,resourcetype=Context,path=/,host=localhost,class=javax.sql.DataSource,name=*",
   "resultAlias": "tomcat.datasource.%host%.%path%.%name%",
   "attribute": "numActive"
}
```

Will match ObjectName: 
```
Catalina:type=Resource,resourcetype=Context,path=/,host=localhost,class=javax.sql.DataSource,name="jdbc/my-datasource"
```

And result alias is:
```
tomcat.datasource.localhost._.jdbc_my_datasource
```

## Expression language 'functions'

JMX exporter supports basic functions with "```#```" based expressions like "```#my_function#```".

List of out-of-the-box functions:

<table>
 <tr><th>Function</th><th>Description</th></tr>
 <tr><td> <code>#hostname#</code> </td><td> Value of <code>InetAddress.getLocalHost().getHostName()</code> </td></tr>
 <tr><td> <code>#escaped_hostname#</code> </td><td> same as <code>#hostname#</code> with "." replaced by "_" </td></tr>
 <tr><td> <code>#canonical_hostname#</code> </td><td> Value of <code>InetAddress.getLocalHost().getCanonicalHostName()</code> </td></tr>
 <tr><td> <code>#escaped_canonical_hostname#</code> </td><td> same as <code>#canonical_hostname#</code> with "." replaced by "_" </td></tr>
 <tr><td> <code>#hostaddress#</code> </td><td> Value of <code>InetAddress.getLocalHost().getHostAddress()</code> </td></tr>
 <tr><td> <code>#escaped_hostaddress#</code> </td><td> same as <code>#hostaddress#</code> with "." replaced by "_" </td></tr>
 </table>

# Detailed Sample

 ```json
{
  "queries": [
    {
      "objectName": "cocktail:type=CocktailManager,name=CocktailManager",
      "resultAlias": "cocktail.cocktailmanager",
      "attribute": "AddedCommentCount"
    },
    {
      "objectName": "java.lang:type=GarbageCollector,name=PS MarkSweep",
      "resultAlias": "jvm.gc.ps-marksweep",
      "attributes": ["CollectionCount", "CollectionTime"]
    },
    {
      "objectName": "java.lang:type=GarbageCollector,name=PS Scavenge",
      "resultAlias": "jvm.gc.ps-scavenge",
      "attributes": ["CollectionCount", "CollectionTime"]
    },
    {
      "objectName": "java.lang:type=Memory",
      "resultAlias": "jvm.memory",
      "attributes": [
        {
          "name": "HeapMemoryUsage",
          "keys": ["committed", "init", "max", "used"]
        },
        {
          "name": "NonHeapMemoryUsage",
          "keys": ["committed", "init", "max", "used"]
        }
      ]
    },
    {
      "objectName": "java.lang:type=Threading",
      "resultAlias": "jvm.thread",
      "attributes": ["ThreadCount", "TotalStartedThreadCount", "DaemonThreadCount"]
    },
    {
      "objectName": "java.lang:type=Runtime",
      "resultAlias": "jvm.runtime",
      "attribute": "Uptime"
    },
    {
      "objectName": "java.lang:type=OperatingSystem",
      "resultAlias": "jvm.operatingsystem",
      "attributes": ["SystemLoadAverage", "ProcessCpuTime", "FreePhysicalMemorySize", "FreeSwapSpaceSize"]
    }
  ],
  "outputWriters": [
    {
      "@class": "org.jmxexporter.output.Slf4jWriter"
    },
    {
      "@class": "org.jmxexporter.output.GraphiteWriter",
      "settings": {
        "host": "${graphite.host:localhost}",
        "port": "${graphite.port:2003}"
      }
    }
  ],
  "queryIntervalInSeconds": 15,
  "numQueryThreads": 1,
  "exportIntervalInSeconds": 30
}
 ```