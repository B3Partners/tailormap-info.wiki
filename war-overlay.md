A [war overlay](https://maven.apache.org/plugins/maven-war-plugin/overlays.html) is a means to extend and build upon a Maven war artifact.

Tailormap artifacts are published in the [B3Partners repository manager](http://repo.b3p.nl/nexus/) so to use any artifacts from that server add the following to the `<repositories>` element of your project pom.

```xml
    <repositories>
        <repository>
            <id>b3p</id>
            <name>Releases and snapshots hosted by B3Partners</name>
            <url>http://repo.b3p.nl/nexus/content/groups/public/</url>
            <snapshots>
                <enabled>true</enabled>
            </snapshots>
        </repository>

```

You can then inherit from the `viewer` artifact as follows:

```xml 
    <dependencies>
        <!-- if you just want to create a custom viewer --> 
        <dependency>
            <groupId>org.Tailormap-mc</groupId>
            <artifactId>viewer</artifactId>
            <version>${Tailormap.version}</version>
            <type>war</type>
            <scope>runtime</scope>
        </dependency>
       <!-- if you want to inherit from any beans or other java classes -->
        <dependency>
            <groupId>org.Tailormap-mc</groupId>
            <artifactId>viewer</artifactId>
            <version>${Tailormap.version}</version>
            <classifier>classes</classifier>
        </dependency>
```

If you just want to create a custom viewer war with some things like [third party components](Use-3rd-party-components) you only need the `viewer` war, if you also want to inherit from the java code you will also need the `-classes` artifact of the war.

You can also inherit from the viewer-admin ofcourse.

For an example see: https://github.com/B3Partners/Tailormap-ibis/