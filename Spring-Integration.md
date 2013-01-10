Declare bean:

```xml
<beans ...
       xmlns:jmxtrans="http://www.jmxtrans.org/schema/embedded"
       xsi:schemaLocation="...
		http://www.jmxtrans.org/schema/embedded http://www.jmxtrans.org/schema/embedded/jmxtrans-1.0.xsd">

   <jmxtrans:jmxtrans id="embedded-jmxtrans" configuration="classpath:jmxtrans.json, ...">

</beans>
```

*Bean properties:*
* `configuration`: delimited list of urls (`classpath:`, `http://...`, `file:/...`). Default value is `classpath:jmxtrans.json, classpath:org/jmxtrans/embedded/config/jmxtrans-internals.json`. Optional.