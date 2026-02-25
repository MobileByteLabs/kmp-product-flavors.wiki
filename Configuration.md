# Configuration Guide

Complete DSL reference for the KMP Product Flavors plugin.

## Extension Properties

```kotlin
kmpFlavors {
    // BuildConfig generation
    generateBuildConfig.set(true)           // Enable/disable BuildConfig
    buildConfigPackage.set("com.example")   // Package for generated class
    buildConfigClassName.set("FlavorConfig") // Class name (default: FlavorConfig)

    // Source sets
    createIntermediateSourceSets.set(true)  // Create webMain/nativeMain

    // Active flavor (usually set via -PkmpFlavor)
    activeFlavor.set("freeDev")
}
```

### Property Reference

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `generateBuildConfig` | `Property<Boolean>` | `true` | Generate BuildConfig Kotlin object |
| `buildConfigPackage` | `Property<String>` | Required | Package name for generated class |
| `buildConfigClassName` | `Property<String>` | `"FlavorConfig"` | Class name for generated config |
| `createIntermediateSourceSets` | `Property<Boolean>` | `true` | Create webMain/nativeMain source sets |
| `activeFlavor` | `Property<String>` | Auto | Active variant name |

---

## Flavor Dimensions

Dimensions define categories for flavors. The variant name is built by combining one flavor from each dimension.

```kotlin
flavorDimensions {
    register("tier") {
        priority.set(0)  // First in variant name
    }
    register("environment") {
        priority.set(1)  // Second in variant name
    }
    register("region") {
        priority.set(2)  // Third in variant name
    }
}
```

### Dimension Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `priority` | `Property<Int>` | `0` | Order in variant name (lower = first) |

### Priority Example

```kotlin
flavorDimensions {
    register("tier") { priority.set(0) }        // First
    register("environment") { priority.set(1) } // Second
}

flavors {
    register("free") { dimension.set("tier") }
    register("dev") { dimension.set("environment") }
}
```

Result: `freeDev` (tier first, environment second)

---

## Flavor Configuration

```kotlin
flavors {
    register("free") {
        // Required if dimensions are defined
        dimension.set("tier")

        // Mark as default for this dimension
        isDefault.set(true)

        // BuildConfig fields
        buildConfigField("Boolean", "IS_PREMIUM", "false")
        buildConfigField("String", "API_KEY", "\"free_key_123\"")
        buildConfigField("Int", "MAX_ITEMS", "10")
        buildConfigField("Long", "TIMEOUT_MS", "30000L")
        buildConfigField("Double", "RATE_LIMIT", "1.5")

        // Per-flavor dependencies
        dependency("implementation", "com.google.ads:ads-sdk:1.0.0")
        dependency("testImplementation", "com.example:test-utils:1.0.0")

        // Application ID suffix (for Android)
        applicationIdSuffix.set(".free")

        // Version name suffix
        versionNameSuffix.set("-free")

        // Custom extras map
        extras.put("analytics_enabled", "true")
        extras.put("feature_flags", "A,B,C")
    }
}
```

### Flavor Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `dimension` | `Property<String>` | - | Dimension this flavor belongs to |
| `isDefault` | `Property<Boolean>` | `false` | Default flavor for dimension |
| `applicationIdSuffix` | `Property<String>` | `""` | Suffix for application ID |
| `versionNameSuffix` | `Property<String>` | `""` | Suffix for version name |
| `extras` | `MapProperty<String, String>` | `{}` | Custom key-value pairs |

### Flavor Methods

| Method | Description |
|--------|-------------|
| `buildConfigField(type, name, value)` | Add compile-time constant |
| `dependency(configuration, notation)` | Add flavor-specific dependency |

---

## BuildConfig Fields

### Supported Types

| Type | Example Value | Generated Code |
|------|--------------|----------------|
| `Boolean` | `"true"` | `const val X: Boolean = true` |
| `String` | `"\"hello\""` | `const val X: String = "hello"` |
| `Int` | `"42"` | `const val X: Int = 42` |
| `Long` | `"100L"` | `const val X: Long = 100L` |
| `Double` | `"3.14"` | `const val X: Double = 3.14` |
| `Float` | `"2.5f"` | `const val X: Float = 2.5f` |

### Example

```kotlin
flavors {
    register("dev") {
        dimension.set("environment")
        buildConfigField("Boolean", "DEBUG", "true")
        buildConfigField("String", "BASE_URL", "\"https://dev-api.example.com\"")
        buildConfigField("Int", "LOG_LEVEL", "3")
        buildConfigField("Long", "CACHE_SIZE", "10485760L")  // 10MB
    }
}
```

Generated:
```kotlin
object FlavorConfig {
    const val DEBUG: Boolean = true
    const val BASE_URL: String = "https://dev-api.example.com"
    const val LOG_LEVEL: Int = 3
    const val CACHE_SIZE: Long = 10485760L
}
```

---

## Per-Flavor Dependencies

Add dependencies that only apply to specific flavors:

```kotlin
flavors {
    register("free") {
        dimension.set("tier")
        // Ad SDK only for free tier
        dependency("implementation", "com.google.android.gms:play-services-ads:22.0.0")
    }
    register("paid") {
        dimension.set("tier")
        // Premium features library
        dependency("implementation", "com.example:premium-features:1.0.0")
    }
    register("dev") {
        dimension.set("environment")
        // Debug tools only in dev
        dependency("implementation", "com.facebook.flipper:flipper:0.200.0")
        dependency("testImplementation", "io.mockk:mockk:1.13.0")
    }
}
```

### Supported Configurations

- `implementation`
- `api`
- `compileOnly`
- `runtimeOnly`
- `testImplementation`
- `testCompileOnly`

---

## Complete Example

```kotlin
plugins {
    kotlin("multiplatform")
    id("io.github.mobilebytelabs.kmp-product-flavors")
}

kotlin {
    androidTarget()
    iosArm64()
    iosSimulatorArm64()
    jvm("desktop")
    js { browser() }
    wasmJs { browser() }
}

kmpFlavors {
    // Enable BuildConfig generation
    generateBuildConfig.set(true)
    buildConfigPackage.set("com.example.app.config")
    buildConfigClassName.set("AppConfig")

    // Enable intermediate source sets (webMain, nativeMain)
    createIntermediateSourceSets.set(true)

    // Define dimensions
    flavorDimensions {
        register("tier") { priority.set(0) }
        register("environment") { priority.set(1) }
    }

    // Define flavors
    flavors {
        // Tier dimension
        register("free") {
            dimension.set("tier")
            isDefault.set(true)
            buildConfigField("Boolean", "IS_PREMIUM", "false")
            buildConfigField("Int", "MAX_DOWNLOADS", "5")
            buildConfigField("Boolean", "SHOW_ADS", "true")
            dependency("implementation", "com.google.ads:mobile-ads:22.0.0")
        }
        register("paid") {
            dimension.set("tier")
            buildConfigField("Boolean", "IS_PREMIUM", "true")
            buildConfigField("Int", "MAX_DOWNLOADS", "1000")
            buildConfigField("Boolean", "SHOW_ADS", "false")
        }

        // Environment dimension
        register("dev") {
            dimension.set("environment")
            isDefault.set(true)
            buildConfigField("String", "BASE_URL", "\"https://dev-api.example.com\"")
            buildConfigField("Boolean", "ENABLE_LOGGING", "true")
            buildConfigField("Int", "LOG_LEVEL", "3")
        }
        register("staging") {
            dimension.set("environment")
            buildConfigField("String", "BASE_URL", "\"https://staging-api.example.com\"")
            buildConfigField("Boolean", "ENABLE_LOGGING", "true")
            buildConfigField("Int", "LOG_LEVEL", "2")
        }
        register("prod") {
            dimension.set("environment")
            buildConfigField("String", "BASE_URL", "\"https://api.example.com\"")
            buildConfigField("Boolean", "ENABLE_LOGGING", "false")
            buildConfigField("Int", "LOG_LEVEL", "0")
        }
    }
}
```

This creates **6 variants**: freeDev, freeStaging, freeProd, paidDev, paidStaging, paidProd

---

## See Also

- [Build Variants](Build-Variants) - Understanding the variant matrix
- [BuildConfig](BuildConfig) - Generated constants in detail
- [Source Sets](Source-Sets) - Source set hierarchy
