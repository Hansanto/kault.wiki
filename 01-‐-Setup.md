Replace `{version}` with the latest version number on Maven Central.

[![Maven Central Version](https://img.shields.io/maven-central/v/io.github.hansanto/kault?style=for-the-badge)](https://search.maven.org/search?q=g:io.github.hansanto+kault)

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

## Engine

The library will search for a [Ktor HTTP Engine](https://ktor.io/docs/client-engines.html) in the dependencies. Remember to add one according to your use.