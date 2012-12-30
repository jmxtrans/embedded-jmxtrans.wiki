

*Query Collection Duration*

 * Should be < 150 micros
 * Graphite formula
```
alias(scale(divideSeries(servers.<<SERVER_NAME>>.jmxexporter.jmxExporter.CollectionDurationInNanos,servers.<<SERVER_NAME>>.jmxexporter.jmxExporter.CollectionCount),0.001),"Query Collection Duration in micro")
```

*Query Collection Duration*

 * Should be < 60 micros
 * Graphite formula
```
alias(scale(divideSeries(servers.<<SERVER_NAME>>.jmxexporter.jmxExporter.CollectionDurationInNanos,servers.<<SERVER_NAME>>.jmxexporter.jmxExporter.CollectedMetricsCount),0.001),"Metric Collection Duration in micro") 
```