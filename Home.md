# KMP Product Flavors Documentation

Welcome to the KMP Product Flavors plugin documentation!

## Quick Links

- [Getting Started](Getting-Started) - Install and configure in 5 minutes
- [Configuration Guide](Configuration) - Full DSL reference
- [Build Variants](Build-Variants) - Understanding the variant matrix
- [Source Sets](Source-Sets) - How source sets are organized
- [BuildConfig Generation](BuildConfig) - Compile-time constants
- [IDE Integration](IDE-Integration) - Run configurations and IDE support
- [Convention Plugin Integration](Convention-Plugin-Integration) - Multi-module projects
- [Migration from Android](Migration-from-Android) - Coming from Android Gradle Plugin

## What is KMP Product Flavors?

KMP Product Flavors brings Android-style product flavor support to **all Kotlin Multiplatform targets**. It allows you to:

- Define multiple build variants (e.g., `freeDev`, `paidProd`)
- Generate compile-time constants per variant
- Create flavor-specific source sets
- Switch between variants easily in your IDE

## Supported Platforms

| Platform | Status |
|----------|--------|
| Android | ✅ Full Support |
| iOS | ✅ Full Support |
| macOS | ✅ Full Support |
| tvOS | ✅ Full Support |
| watchOS | ✅ Full Support |
| Desktop/JVM | ✅ Full Support |
| Linux | ✅ Full Support |
| Windows (MinGW) | ✅ Full Support |
| JavaScript | ✅ Full Support |
| WebAssembly | ✅ Full Support |

## Example

```kotlin
kmpFlavors {
    flavorDimensions {
        register("tier") { priority.set(0) }
        register("environment") { priority.set(1) }
    }

    flavors {
        register("free") { dimension.set("tier"); isDefault.set(true) }
        register("paid") { dimension.set("tier") }
        register("dev") { dimension.set("environment"); isDefault.set(true) }
        register("prod") { dimension.set("environment") }
    }
}
```

This creates **4 variants**: `freeDev`, `freeProd`, `paidDev`, `paidProd`

## Getting Help

- [GitHub Issues](https://github.com/MobileByteLabs/kmp-product-flavors/issues)
- [Sample Projects](https://github.com/MobileByteLabs/kmp-product-flavors/tree/main/samples)
