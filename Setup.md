# Setup

## 📥 Installation
[![GitHub License](https://img.shields.io/github/license/GamerCoder215/SuperAdvancements)](https://github.com/GamerCoder215/SuperAdvancements/blob/master/LICENSE)
[![Project Status](https://github.com/GamerCoder215/SuperAdvancements/actions/workflows/build.yml/badge.svg)](https://github.com/GamerCoder215/SuperAdvancements/actions/workflows/build.yml)
[![](https://jitpack.io/v/GamerCoder215/SuperAdvancements.svg)](https://jitpack.io/#GamerCoder215/SuperAdvancements)
[![](https://jitci.com/gh/GamerCoder215/SuperAdvancements/svg)](https://jitci.com/gh/GamerCoder215/SuperAdvancements)
![GitHub release (latest by date)](https://img.shields.io/github/v/release/GamerCoder215/SuperAdvancements?style=plastic)

<details>
    <summary>Maven</summary>

```xml
<project>
    
    <!-- Import CodeMC Repo -->
    
    <repositories>
        <repository>
            <id>codemc-releases</id>
            <url>https://repo.codemc.io/repository/maven-releases/</url>
        </repository>
    </repositories>
    
    <dependencies>
        <!-- Replace [VERSION] with your Project Version -->

        <!-- 'superadvancements-spigot' for developing with Strings and BaseComponents -->
        <dependency>
            <groupId>me.gamercoder215.superadvancements</groupId>
            <artifactId>superadvancements-spigot</artifactId>
            <version>[VERSION]</version>
        </dependency>

        <!-- 'superadvancements-paper' for developing with Adventure Components -->
        <dependency>
            <groupId>me.gamercoder215.superadvancements</groupId>
            <artifactId>superadvancements-paper</artifactId>
            <version>[VERSION]</version>
        </dependency>
    </dependencies>
    
</project>
```
</details>

<details>
    <summary>Gradle (Groovy)</summary>

```gradle
repositories {
    maven { url 'https://repo.codemc.io/repository/maven-releases/' }
}

dependencies {
    // Replace [VERSION] with your Project Version

    // 'superadvancements-spigot' for developing with Strings and BaseComponents
    implementation 'me.gamercoder215.superadvancements:superadvancements-spigot:[VERSION]'

    // 'superadvancements-paper' for developing with Adventure Components
    implementation 'me.gamercoder215.superadvancements:superadvancements-paper:[VERSION]'
}
```
</details>

<details>
    <summary>Gradle (Kotlin DSL)</summary>

```kotlin
repositories {
    maven(url = "https://repo.codemc.io/repository/maven-releases/")
}

dependencies {
    // Replace [VERSION] with your Project Version

    // 'superadvancements-spigot' for developing with Strings and BaseComponents
    implementation("me.gamercoder215.superadvancements:superadvancements-spigot:[VERSION]")

    // 'superadvancements-paper' for developing with Adventure Components
    implementation("me.gamercoder215.superadvancements:superadvancements-paper:[VERSION]")
}
```
</details>

<details>
  <summary>External JAR</summary>

JAR Builds of SuperAdvancements for Bukkit, Spigot, and Paper are available here:

https://ci.codemc.io/job/gamercoder215/job/SuperAdvancements/
</details>