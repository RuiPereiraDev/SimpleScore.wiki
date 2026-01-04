## Developer API

### Adding SimpleScore API to your project

#### Gradle (Kotlin DSL)
```gradle
repositories {
    maven("https://jitpack.io") {
        name = "jitpack.io"
    }
}

dependencies {
    compileOnly("com.r4g3baby.simplescore:simplescore-api:v4.2.0")
}
```

#### Apache Maven
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.r4g3baby.simplescore</groupId>
        <artifactId>simplescore-api</artifactId>
        <version>v4.2.0</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```