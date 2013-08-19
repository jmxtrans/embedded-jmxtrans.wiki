# Version 1.0.9: 2013/08/05

* Output - new [Stackdriver Writer](Stackdriver-Writer) by @ekilby 
* Output - new [CopperEgg Writer](Copperegg-writer) by @sjohnsoncopperegg 

# Version 1.0.8: 2013/06/23

* Fix - `GraphiteWriter` and `GraphitePickleWriter` don't perfoem the hostname -> ip-address DNS resolution each time a new socket is created.

# Version 1.0.7: 2013/05/12

* Output - Graphite HTTP Protocol as described in [http post interface for graphite / carbon
](https://answers.launchpad.net/graphite/+question/213436) thanks to [@simonmazas](https://github.com/simonmazas).
* New expression language functions: `#reversed_hostname#`, `#reversed_canonical_hostname#`. See [Expression Language / Functions](https://github.com/jmxtrans/embedded-jmxtrans/wiki/Expression-Language#functions).
* Bugfix: don't escape '.' in expression language functions results.

# Version 1.0.6: 2013/04/13

* Output - Support [Graphite Pickle Protocol](https://github.com/jmxtrans/embedded-jmxtrans/wiki/Graphite-Pickle-Writer)
* Output - Support [Librato Monitoring Service](https://github.com/jmxtrans/embedded-jmxtrans/wiki/Librato-Writer)
* Integration - new [Plain Java Servlet application](https://github.com/jmxtrans/embedded-jmxtrans/wiki/Plain-Java-Servlet-Integration) integration