To connect DarkWaterAPI to the plugin via Maven, you need to write the following in your build system:

## Stable releases

### Maven

```xml
<repositories>
  <repository>
    <id>darkwaterapi</id>
    <url>https://repo.kiinse.me/releases</url>
  </repository>
</repositories>

<dependencies>
  <dependency>
    <groupId>kiinse.plugins.api</groupId>
    <artifactId>DarkWaterAPI</artifactId>
    <version>ENTER_VERSION_HERE</version>
    <scope>provided</scope>
  </dependency>
</dependencies>
```

### Gradle

```groovy
repositories {
    maven {
        url "https://repo.kiinse.me/releases"
    }
}

dependencies {
    compileOnly 'kiinse.plugins.api:DarkWaterAPI:ENTER_VERSION_HERE'
}
```

----

## Beta releases

**For Beta releases use the following repositories:**

### Maven

```xml
<repositories>
  <repository>
    <id>darkwaterapi</id>
    <url>https://repo.kiinse.me/snapshots</url>
  </repository>
</repositories>
```

### Gradle

```groovy
repositories {
    maven {
        url "https://repo.kiinse.me/snapshots"
    }
}
```