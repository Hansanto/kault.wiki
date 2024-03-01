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
  implementation("io.github.hansanto:kault:{version}")
  // for jvm environment
  implementation("io.github.hansanto:kault-jvm:{version}")
  // for js environment
  implementation("io.github.hansanto:kault-js:{version}")
  // for native environment
  implementation("io.github.hansanto:kault-native:{version}")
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

# Dependencies
## Ktor

The library is using [ktor](https://ktor.io/) but doesn't force an [engine](https://ktor.io/docs/engines.html).

Consequently, you need to include an [engine](https://ktor.io/docs/engines.html) in your dependencies in addition to this library.

The version of [Ktor engine](https://ktor.io/docs/engines.html) must be greater or equal to `3.0.0` (due to a missing feature in previous versions).

> [!NOTE]  
> You can check the version used in [setting.gradle.kts](https://github.com/Hansanto/kault/blob/main/settings.gradle.kts).