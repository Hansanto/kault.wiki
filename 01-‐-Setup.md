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

# HTTP Engine

The library will search a [Ktor HTTP Engine](https://ktor.io/docs/client-engines.html) in the dependencies. Don't forget to add one according to your use.