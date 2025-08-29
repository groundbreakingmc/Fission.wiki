# Quick Start Guide

## Installation

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.groundbreakingmc</groupId>
    <artifactId>Fission</artifactId>
    <version>1.0.0</version>
</dependency>
```
```kotlin
repositories {
    maven {
        name = "jitpack"
        url = uri("https://jitpack.io")
    }
}
dependencies {
    implementation("com.github.groundbreakingmc:Fission:1.0.0")
}
```

## Basic Usage
```java
// 1. Read entire file
String content = Fission.readString("file.txt");

// 2. Read lines
List<String> lines = Fission.readLines("file.txt");

// 3. Character streaming
CharSource source = Fission.chars("file.txt");
while (source.hasNext()) {
    char ch = (char) source.read();
}
```

## Next Steps
- Explore [API Reference](API-Reference)
- Learn [Parsing Patterns](Parsing-Patterns)