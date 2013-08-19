Locate the `jmxtrans.json` file you are using to to integrate jmxtrans with your webapp.
In the "OutputWriters" array, add the following block to enable the CopperEggWriter:

```json
{
    "@class": "org.jmxtrans.embedded.output.CopperEggWriter",
    "settings": {
        "source": "${CopperEgg.source:#hostname#}",
        "username": "${CopperEgg.username}",
        "token": "${CopperEgg.token}",
        "enabled": "${CopperEgg.enabled:true}"
    }
}
```

Where:

* `${CopperEgg.username}` is your CopperEgg username injected with a embedded-jmxtrans [Property Placeholder](Expression-Language)
* `${CopperEgg.token}` is your CopperEgg API Key injected with a embedded-jmxtrans [Property Placeholder](Expression-Language)

Please note that instead of using property pleceholder, you can directly inject the CopperEgg username and api keys.

### Create a `copperegg_config.json` file

This file is used to define the metric groups that embedded-jmxtrans will monitor, as well as define two dashboards where the monitored metrics will be displayed.

If you are just starting with CopperEgg monitoring, just copy the `copperegg_default_config.json` to `copperegg_config.json`. `copperegg_config.json` should reside in the same directory as your `jmxtrans.json` file.

The `copperegg_default_config.json` file can be found here:
  https://github.com/CopperEgg/embedded-jmxtrans-samples/blob/master/embedded-jmxtrans-webapp-coktail/src/main/resources/copperegg_default_config.json