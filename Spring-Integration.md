Declare bean:

```xml
<beans ...>
   <bean id="jmxExporter" class="org.jmxexporter.JmxExporterFactory" />
   ...
</beans>
```

Available bean properties:
* `configurationUrl`: delimited list of urls (`classpath:`, `http://...`, `file:/...`)
* `configurationUrls`: Spring List of configuration file urls.