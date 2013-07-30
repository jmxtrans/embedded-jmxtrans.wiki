```xml
Locate the jmxtrans.json file you are using to to integrate jmxtrans with your webapp.
In the "OutputWriters" array, add the following block to enable the CopperEggWriter:
    {
        "@class": "org.jmxtrans.embedded.output.CopperEggWriter",
        "settings": {
            "source": "${CopperEgg.source:#hostname#}",
            "username": "${CopperEgg.username:<YOUR_USER_NAME>}",
            "token": "${CopperEgg.token:<YOUR_APIKEY>}",
            "enabled": "${CopperEgg.enabled:true}"
        }
    }
Now add your username and CopperEgg APIKey:
    Replace  <YOURUSERNAMEHERE>  with your user name
    Replace  <YOURAPIKEY> with your CopperEgg APIKEY
Save and close jmxtrans.json
```

### Create a copperegg_config.json file
This file is used to define the metric groups that jmxtrans will monitor, as well as define two dashboards where the monitored metrics will be displayed.
If you are just starting with CopperEgg monitoring, just copy the copperegg_default_config.json to copperegg_config.json. copperegg_config.json should 
reside in the same directory as your jmxtrans.json file.

The copperegg_default_config.json file can be found here:
  https://github.com/CopperEgg/embedded-jmxtrans-samples/blob/master/embedded-jmxtrans-webapp-coktail/src/main/resources/copperegg_default_config.json