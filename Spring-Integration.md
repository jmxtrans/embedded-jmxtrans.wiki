Declare bean:

```xml
<beans ...>
   <bean id="jmxExporter" class="org.jmxtrans.embedded.EmbeddedJmxTransFactory" />
   ...
</beans>
```

*Bean properties:*
* `configurationUrl`: delimited list of urls (`classpath:`, `http://...`, `file:/...`). Default value is `classpath:jmxtrans.json, classpath:org/jmxtrans/embedded/config/jmxtrans-internals.json`. Optional.
* `configurationUrls`: Spring List of configuration file urls. Optional.