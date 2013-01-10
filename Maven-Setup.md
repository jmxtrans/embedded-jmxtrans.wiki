**NOTE: artifacts are not yet deployed on Maven Central repository nor on (http://oss.sonatype.org/)**

Add the following dependency to your `pom.xml`:

```xml
<dependencies>
   <dependency>
        <groupId>org.jmxtrans.embedded</groupId>
        <artifactId>embedded-jmxtrans</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </dependency>
</dependencies>
```

**Note:** embedded-jmxtrans is not yet available in Maven Central Repo, please download artifact from [oss.sonatype.org](https://oss.sonatype.org) snapshosts repo .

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