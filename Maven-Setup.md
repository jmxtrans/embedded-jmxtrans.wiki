Add the following dependency to your `pom.xml`:

```xml
<dependencies>
   <dependency>
        <groupId>org.jmxtrans.embedded</groupId>
        <artifactId>embedded-jmxtrans</artifactId>
        <version>1.0.3</version>
    </dependency>
</dependencies>
```


**Release Repository**

`embedded-jmxtrans` releases are deployed on [Maven Central Repository](http://www.maven.org). You don't need to declare any additional repository in your maven configuration (`pom.xml` or `settings.xml`).


**Snapshot Repository**

`embedded-jmxtrans` snapshots are deployed on [jmxtrans CloudBees Repository](http://repository-jmxtrans.forge.cloudbees.com/snapshot/). 

To use snapshots versions of embedded-jmxtrans in your project, declare jmxtrans CloudBees Repository in your maven configuration (`pom.xml` or `settings.xml`).
 
```xml
<repositories>
    <repository>
        <id>cloudbees-jmxtrans-snapshots</id>
        <url>http://repository-jmxtrans.forge.cloudbees.com/snapshot/</url>
        <releases>
            <enabled>false</enabled>
        </releases>
        <snapshots>
            <enabled>true</enabled>
        </snapshots>
    </repository>
</repositories>
```