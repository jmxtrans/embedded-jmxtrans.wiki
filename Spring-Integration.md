Declare bean:

```xml
<beans ...
       xmlns:jmxtrans="http://www.jmxtrans.org/schema/embedded"
       xsi:schemaLocation="...
		http://www.jmxtrans.org/schema/embedded http://www.jmxtrans.org/schema/embedded/jmxtrans-1.0.xsd">

    <jmxtrans:jmxtrans>
        <jmxtrans:configuration>classpath:jmxtrans.json</jmxtrans:configuration>
        <jmxtrans:configuration>classpath:org/jmxtrans/embedded/config/tomcat-6.json</jmxtrans:configuration>
        <jmxtrans:configuration>classpath:org/jmxtrans/embedded/config/jmxtrans-internals.json</jmxtrans:configuration>
        <jmxtrans:configuration>classpath:org/jmxtrans/embedded/config/jvm-sun-hotspot.json</jmxtrans:configuration>
    </jmxtrans:jmxtrans>
</beans>
```

**<jmxtrans:jmxtrans />**
* `id`: optional id of the Spring bean. Default "jmxtrans"
* `configuration`: coma delimited list of urls (`classpath:`, `http://...`, `file:/...`). Default value is `classpath:jmxtrans.json, classpath:org/jmxtrans/embedded/config/jmxtrans-internals.json`. Optional.
* `ignore-configuration-not-found`: Specifies if failure to find the JSON configuration resource location should be ignored.  Default is "false", meaning that if there is no file in the configuration specified an exception will be raised at runtime
* 0..* children elements `<jmxtrans:configuration>`: urls of json configuration files (`classpath:`, `http://...`, `file:/...`) .