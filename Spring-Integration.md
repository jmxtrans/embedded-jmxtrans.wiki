Declare bean:

```xml
<beans ...>
   <bean id="jmxExporter" class="org.jmxexporter.JmxExporterFactory" />
   ...
</beans>
```

*Bean properties:*
* `configurationUrl`: delimited list of urls (`classpath:`, `http://...`, `file:/...`). Default value is `classpath:jmxexporter.json`. Optional.
* `configurationUrls`: Spring List of configuration file urls. Optional.