

Send metrics to [Librato](https://metrics.librato.com/) monitoring metrics service.

* Source: [LibratoWriter.java](https://github.com/jmxtrans/embedded-jmxtrans/blob/master/src/main/java/org/jmxtrans/embedded/output/LibratoWriter.java), [javadoc](http://jmxtrans.github.com/embedded-jmxtrans/apidocs/index.html?org/jmxtrans/embedded/output/LibratoWriter.html)
* The Librato Writer uses the [POST /v1/metrics](http://dev.librato.com/v1/post/metrics) HTTP API.

## Counter and Gauge metrics configuration

Librato distinguishes 2 types of metrics: `counter` (ever increasing values like 'request count') and `gauge` (fluctuating values like 'pool size'). The metric type is defined the the jmxtrans query configuration specifying `type` for the given `attribute`. If no `type` is defined, metric are seen as counters.

Sample query configuration with `gauge` and `counter` metrics:

```json
{
  "objectName": "java.lang:type=OperatingSystem",
  "attributes": [
      {
          "name": "SystemLoadAverage",
          "type":"gauge"
      },
      {
          "name": "ProcessCpuTime",
          "type":"counter"
      }
  ]
}
```
## Settings
 * `url`: Librato server URL. Optional, default value: `https://metrics-api.librato.com/v1/metrics`.
 * `user`: Librato user. Mandatory.
 * `token`: Librato token. Mandatory.
 * `libratoApiTimeoutInMillis`: read timeout of the calls to Librato HTTP API. Optional, default value: 1000.
 * `enabled`: flag to enable/disable the writer. Optional, default value: `true`.
 * `source`: Librato . Optional, default value: `#hostname#` (the hostname of the server).

## Sample configuration

```json
"outputWriters": [
    {
        "@class": "org.jmxtrans.embedded.output.LibratoWriter",
        "settings": {
            "username": "${librato.username:}",
            "token": "${librato.token:}",
            "enabled": "${librato.enabled:false}"
        }
    }
]
```

**Note**: this sample uses default blank values for `username` and `token` to allow "zero config" setup on dev environment (by default, `"enabled": false`).
