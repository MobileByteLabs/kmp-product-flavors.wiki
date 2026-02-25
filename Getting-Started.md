# Getting Started

This guide will help you set up KMP Product Flavors in your Kotlin Multiplatform project.

## Prerequisites

- Kotlin 2.0.0+
- Gradle 8.0+
- An existing KMP project with `kotlin("multiplatform")` plugin applied

## Installation

### Option 1: Gradle Plugin Portal (Recommended)

```kotlin
// build.gradle.kts
plugins {
    kotlin("multiplatform") version "2.1.0"
    id("io.github.mobilebytelabs.kmp-product-flavors") version "1.0.1"
}
```

### Option 2: Maven Central

```kotlin
// settings.gradle.kts
pluginManagement {
    repositories {
        mavenCentral()
        gradlePluginPortal()
    }
}

// build.gradle.kts
plugins {
    kotlin("multiplatform") version "2.1.0"
    id("io.github.mobilebytelabs.kmp-product-flavors") version "1.0.1"
}
```

### Option 3: Local Development (includeBuild)

```kotlin
// settings.gradle.kts
pluginManagement {
    includeBuild("path/to/kmp-product-flavors/build-logic")
}

// build.gradle.kts
plugins {
    kotlin("multiplatform")
    id("io.github.mobilebytelabs.kmp-product-flavors")
}
```

## Basic Configuration

### Step 1: Define Your Targets

First, ensure you have KMP targets defined:

```kotlin
kotlin {
    androidTarget()
    iosArm64()
    iosSimulatorArm64()
    jvm("desktop")
}
```

### Step 2: Configure Flavors

Add the `kmpFlavors` block:

```kotlin
kmpFlavors {
    // Enable BuildConfig generation
    generateBuildConfig.set(true)
    buildConfigPackage.set("com.example.app")

    // Define flavor dimensions
    flavorDimensions {
        register("tier") { priority.set(0) }      // First in variant name
        register("environment") { priority.set(1) } // Second in variant name
    }

    // Define flavors
    flavors {
        // Tier dimension
        register("free") {
            dimension.set("tier")
            isDefault.set(true)
            buildConfigField("Boolean", "IS_PREMIUM", "false")
            buildConfigField("Int", "MAX_ITEMS", "10")
        }
        register("paid") {
            dimension.set("tier")
            buildConfigField("Boolean", "IS_PREMIUM", "true")
            buildConfigField("Int", "MAX_ITEMS", "1000")
        }

        // Environment dimension
        register("dev") {
            dimension.set("environment")
            isDefault.set(true)
            buildConfigField("String", "BASE_URL", "\"https://dev-api.example.com\"")
        }
        register("prod") {
            dimension.set("environment")
            buildConfigField("String", "BASE_URL", "\"https://api.example.com\"")
        }
    }
}
```

### Step 3: Create Source Directories

Create flavor-specific source directories:

```
src/
├── commonMain/kotlin/          # Shared code (all variants)
├── commonFree/kotlin/          # Free tier code
├── commonPaid/kotlin/          # Paid tier code
├── commonDev/kotlin/           # Dev environment code
├── commonProd/kotlin/          # Prod environment code
└── androidFree/kotlin/         # Android + Free specific
```

### Step 4: Build and Run

```bash
# Build with default flavor (freeDev)
./gradlew build

# Build with specific flavor
./gradlew build -PkmpFlavor=paidProd

# List all available flavors
./gradlew listFlavors
```

## Using BuildConfig

Access generated constants in your code:

```kotlin
// src/commonMain/kotlin/com/example/App.kt
package com.example.app

fun getConfig(): String {
    return """
        Variant: ${FlavorConfig.VARIANT_NAME}
        Premium: ${FlavorConfig.IS_PREMIUM}
        Max Items: ${FlavorConfig.MAX_ITEMS}
        API URL: ${FlavorConfig.BASE_URL}
    """.trimIndent()
}
```

## Next Steps

- [Configuration Guide](Configuration) - Full DSL reference
- [Build Variants](Build-Variants) - Understanding the 2^n variant matrix
- [IDE Integration](IDE-Integration) - Set up run configurations
- [Convention Plugin Integration](Convention-Plugin-Integration) - For multi-module projects
