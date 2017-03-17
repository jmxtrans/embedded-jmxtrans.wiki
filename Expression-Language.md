EmbeddedJmxTrans uses an expression language based on property placeholders (e.g. "`${graphite.host:2003}`", ObjectName properties (e.g. "`%name%`") and _basic functions_ (e.g. "`#canonical_hostname#`").


# Property placeholders

EmbeddedJmxTrans supports property placeholders with the `{prop-name[:default-value]}` syntax. 

The `default-value` is optional. An exception is raised if no default value is defined and the property placeholder is not found.

Environment variables are looked-up in the following order:

1. JVM system properties (```System.getProperty("graphite.host")```)
1. JVM environment variables (```System.getenv("graphite.host")```)
1. JVM environment variables after a "to-upper-case + dot-to-underscore" transformation (```System.getenv("GRAPHITE_HOST")```)

# JMX ObjectName properties based variables

Query `resultAlias` support usage of ObjectName properties with the `%myproperty%` syntax.

ObjectName property values are escaped with the following rules:

* If a value of a property is escaped with double quotes (see ```ObjectName.quote(value)```), the double quotes are removed from the EmbeddedJmxTrans resolved value (e.g. if ```"mydatasource"``` -> ```mydatasource```).
* Non alpha-numeric letters are replaced by underscore: ```'_'``` (e.g. ```jdbc/my-datasource``` -> ```jdbc_my_datasource```).
* It is possible to not escape dots ```'.'``` in ObjectNames by configuring resultNameStrategy to not escape dots

*Sample of ObjectName property usage in query `resultAlias`*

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

And `resultAlias` will be:
```
tomcat.datasource.localhost._.jdbc_my_datasource
```

*Example configuration having dots in ObjectNames **not** replaced*
```json
{
      "objectName": "org:name=org.jmxtrans.embedded.*",
      "resultAlias": "%name%",
      "attribute": "Value",
      "resultNameStrategy": {
        "replaceDotsInObjectName": true
      }
}
```

This will match all Objects with ObjectName starting with *org.jmxtrans.embedded.*

An example `resultAlias` will look like:
```
org.jmxtrans.embedded.nested.metric
```

While in the past it would have been:

```
org_jmxtrans_embedded_nested_metric
```

# Functions

EmbeddedJmxTrans supports _basic functions_ with "```#```" based expressions like "```#my_function#```".

List of out-of-the-box functions:

<table>
 <tr><th>Function</th><th>Description</th></tr>
 <tr><td> <code>#hostname#</code> </td><td> Value of <code>InetAddress.getLocalHost().getHostName()</code> </td></tr>
 <tr><td> <code>#reversed_hostname#</code> </td><td> Same as <code>#hostname#</code> in the reverse order (e.g. <code>server1.mycompany.com</code> -> <code>com.mycompany.server1</code>)</td></tr>
 <tr><td> <code>#escaped_hostname#</code> </td><td> same as <code>#hostname#</code> with "." replaced by "_" (e.g. <code>server1.mycompany.com</code> -> <code>server1_mycompany_com</code>)</td></tr>
 <tr><td> <code>#canonical_hostname#</code> </td><td> Value of <code>InetAddress.getLocalHost().getCanonicalHostName()</code> </td></tr>
 <tr><td> <code>#reversed_canonical_hostname#</code> </td><td> same as <code>#canonical_hostname#</code> in the reverse order (e.g. <code>server1.mycompany.com</code> -> <code>com.mycompany.server1</code>) </td></tr>
 <tr><td> <code>#escaped_canonical_hostname#</code> </td><td> same as <code>#canonical_hostname#</code> with "." replaced by "_" (e.g. <code>server1.mycompany.com</code> -> <code>server1_mycompany_com</code>)</td></tr>
 <tr><td> <code>#hostaddress#</code> </td><td> Value of <code>InetAddress.getLocalHost().getHostAddress()</code> </td></tr>
 <tr><td> <code>#escaped_hostaddress#</code> </td><td> same as <code>#hostaddress#</code> with "." replaced by "_" </td></tr>
 </table>