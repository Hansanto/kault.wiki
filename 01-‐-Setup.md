Replace `{version}` with the latest version number on Maven Central.

[![Download](https://maven-badges.herokuapp.com/maven-central/io.github.hansanto/kault/badge.svg?style=for-the-badge&logo=appveyor)](https://search.maven.org/search?q=g:io.github.hansanto+kault)

# Build tools
## Gradle (groovy)
```groovy
repositories {
    mavenCentral()
}
```

```groovy
dependencies {
  // for common environment
  implementation 'io.github.hansanto:kault:{version}'
  // for jvm environment
  implementation 'io.github.hansanto:kault-jvm:{version}'
  // for js environment
  implementation 'io.github.hansanto:kault-js:{version}'
  // for native environment
  implementation 'io.github.hansanto:kault-native:{version}'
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
  // for common environment
  implementation("io.github.hansanto:kault:{version}")
  // for jvm environment
  implementation("io.github.hansanto:kault-jvm:{version}")
  // for js environment
  implementation("io.github.hansanto:kault-js:{version}")
  // for native environment
  implementation("io.github.hansanto:kault-native:{version}")
}
```

## Maven
```xml
<dependencies>
  <!-- for common environment -->
  <dependency>
      <groupId>io.github.hansanto</groupId>
      <artifactId>kault</artifactId>
      <version>{version}</version>
  </dependency>

  <!-- for jvm environment -->
  <dependency>
      <groupId>io.github.hansanto</groupId>
      <artifactId>kault-jvm</artifactId>
      <version>{version}</version>
  </dependency>
  
  <!-- for js environment -->
  <dependency>
    <groupId>io.github.hansanto</groupId>
    <artifactId>kault-js</artifactId>
    <version>{version}</version>
  </dependency>
  
  <!-- for native environment -->
  <dependency>
    <groupId>io.github.hansanto</groupId>
    <artifactId>kault-native</artifactId>
    <version>{version}</version>
  </dependency>
</dependencies>
```

# Ktor

## Version

For some limitations reason (double read of API response), we are using the version [3.0.0-beta-1](https://github.com/ktorio/ktor/releases/tag/3.0.0-beta-1) of the dependency. Consequently, you need to use this version or greater to use our client.

```kotlin
plugins {
    id("io.ktor.plugin") version "3.0.0-beta-1"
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