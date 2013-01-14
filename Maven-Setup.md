**NOTE:** artifacts are not yet deployed on Maven Central repository.

Add the following dependency to your `pom.xml`:

```xml
<dependencies>
   <dependency>
        <groupId>org.jmxtrans.embedded</groupId>
        <artifactId>embedded-jmxtrans</artifactId>
        <version>1.0.0</version>
    </dependency>
</dependencies>
```


**Release Repository**

embedded-jmxtrans releases are deployed on [Maven Central Repository](http://www.maven.org). You don't need to declare any additional repository in your maven configuration (`pom.xml` or `settings.xml`).


**Snapshot Repository**

embedded-jmxtrans snapshots are deployed on [Sonatype OSS Repository](https://oss.sonatype.org/). 

To use snapshots versions of embedded-jmxtrans in your project, declare Sonatype OSS Repository in your maven configuration (`pom.xml` or `settings.xml`).
 
```xml
<repositories>
    <repository>
        <id>sonatype-nexus-snapshots</id>
        <url>https://oss.sonatype.org/content/repositories/snapshots/</url>
        <releases>
            <enabled>false</enabled>
        </releases>
        <snapshots>
            <enabled>true</enabled>
        </snapshots>
    </repository>
</repositories>
```