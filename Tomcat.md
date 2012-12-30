* JMX Exporter configuration URL: `classpath:org/jmxexporter/config/tomcat-6.json`
* Source: [tomcat-6.json](https://github.com/cyrille-leclerc/jmxexporter/blob/master/src/main/resources/org/jmxexporter/config/tomcat-6.json)
* Collected Metrics
** Thread Pools
** Sessions
** JDBC Data Sources
** Global Request Processor
** Servlets
* Spring configuration:
```xml
<bean id="jmxExporter" class="org.jmxexporter.JmxExporterFactory">
  <property name="configurationUrls">
    <list>
      <value>classpath:org/jmxexporter/config/tomcat-6.json</value>
      ...
    </list>
  </property>
</bean>
```

**Note**: configuration templates are generic and may not exactly fit your needs but are always useful for copy/paste.