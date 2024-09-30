Replace `{version}` with the latest version number on Maven Central.

![Maven Central Version](https://img.shields.io/maven-central/v/io.github.hansanto/kault?style=for-the-badge)

# Build tools
## Gradle (groovy)
```groovy
repositories {
    mavenCentral()
}
```

```groovy
dependencies {
  implementation 'io.github.hansanto:kault:{version}'
}
```

## Gradle (kotlin)
```kotlin
repositories {
    mavenCentral()
}
```
```kotlin
dependencies {
  implementation("io.github.hansanto:kault:{version}")
}
```

## Maven
```xml
<dependencies>
  <dependency>
      <groupId>io.github.hansanto</groupId>
      <artifactId>kault</artifactId>
      <version>{version}</version>
  </dependency>
</dependencies>
```

# Ktor

## Version

For some reason (double read of API response), we are using version [3.0.0-beta-2](https://github.com/ktorio/ktor/releases/tag/3.0.0-beta-2). Consequently, you need to use this version or greater to use our client.

```kotlin
plugins {
    id("io.ktor.plugin") version "3.0.0-beta-2"
}

repositories {
    maven("https://maven.pkg.jetbrains.space/public/p/ktor/eap")
}

dependencies {
    implementation("io.ktor:ktor-client-<engine>")
}
```


## Engine

The library will search a [Ktor HTTP Engine](https://ktor.io/docs/client-engines.html) in the dependencies. Don't forget to add one according to your use.