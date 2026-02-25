# Convention Plugin Integration

This guide shows how to integrate KMP Product Flavors into your project's convention plugins for a clean, centralized configuration.

## Overview

Convention plugins allow you to:
- Define flavor configuration once, apply everywhere
- Ensure consistent flavor setup across all modules
- Simplify module-level build files

## Setup

### 1. Add the Plugin to Version Catalog

In `gradle/libs.versions.toml`:

```toml
[versions]
kmpProductFlavors = "1.0.1"

[plugins]
kmp-product-flavors = { id = "com.mobilebytelabs.kmp.flavors", version.ref = "kmpProductFlavors" }
```

### 2. Add to Convention Plugin Module

In `build-logic/convention/build.gradle.kts`:

```kotlin
dependencies {
    // Other dependencies...
    implementation(libs.plugins.kmp.product.flavors.toDep())
}

// Helper extension to convert plugin to dependency notation
fun Provider<PluginDependency>.toDep() = map {
    "${it.pluginId}:${it.pluginId}.gradle.plugin:${it.version}"
}
```

### 3. Create Centralized Flavor Configuration

Create `build-logic/convention/src/main/kotlin/org/convention/KmpFlavors.kt`:

```kotlin
package org.convention

import com.mobilebytelabs.kmpflavors.dsl.KmpFlavorsExtension
import org.gradle.api.Project

/**
 * Centralized KMP flavor configuration.
 * Modify dimensions and flavors here to apply across all modules.
 */
object KmpFlavors {

    fun configure(project: Project, extension: KmpFlavorsExtension) {
        extension.apply {
            // Define flavor dimensions with priority
            flavorDimensions {
                register("environment") {
                    priority.set(0)
                }
            }

            // Define flavors for each dimension
            flavors {
                register("demo") {
                    dimension.set("environment")
                    isDefault.set(true)
                }
                register("prod") {
                    dimension.set("environment")
                }
            }

            // Configure BuildConfig generation
            buildConfig {
                packageName.set("${project.group}.${project.name}.config")
                className.set("FlavorConfig")
            }
        }
    }
}
```

### 4. Create KMP Flavors Convention Plugin

Create `build-logic/convention/src/main/kotlin/KMPFlavorsConventionPlugin.kt`:

```kotlin
import com.mobilebytelabs.kmpflavors.dsl.KmpFlavorsExtension
import org.convention.KmpFlavors
import org.gradle.api.Plugin
import org.gradle.api.Project

class KMPFlavorsConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) {
        with(target) {
            pluginManager.apply("com.mobilebytelabs.kmp.flavors")

            extensions.configure(KmpFlavorsExtension::class.java) { extension ->
                KmpFlavors.configure(this, extension)
            }
        }
    }
}
```

### 5. Register the Convention Plugin

In `build-logic/convention/build.gradle.kts`:

```kotlin
gradlePlugin {
    plugins {
        // Other plugins...

        register("kmpFlavors") {
            id = "org.convention.kmp.flavors"
            implementationClass = "KMPFlavorsConventionPlugin"
        }
    }
}
```

### 6. Apply in Library Convention Plugins

In your `KMPLibraryConventionPlugin.kt`:

```kotlin
class KMPLibraryConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) {
        with(target) {
            with(pluginManager) {
                apply("com.android.library")
                apply("org.jetbrains.kotlin.multiplatform")
                apply("org.convention.kmp.flavors")  // Apply flavors
                // Other plugins...
            }
        }
    }
}
```

## Multi-Dimensional Example

For projects with multiple flavor dimensions (e.g., tier + environment):

```kotlin
object KmpFlavors {
    fun configure(project: Project, extension: KmpFlavorsExtension) {
        extension.apply {
            flavorDimensions {
                register("tier") { priority.set(0) }
                register("environment") { priority.set(1) }
            }

            flavors {
                // Tier flavors
                register("free") {
                    dimension.set("tier")
                    isDefault.set(true)
                }
                register("paid") {
                    dimension.set("tier")
                }

                // Environment flavors
                register("dev") {
                    dimension.set("environment")
                    isDefault.set(true)
                }
                register("prod") {
                    dimension.set("environment")
                }
            }
        }
    }
}
```

This creates 4 variants: `freeDev`, `freeProd`, `paidDev`, `paidProd`

## Flavor-Specific Dependencies

Add dependencies that only apply to specific flavors:

```kotlin
flavors {
    register("paid") {
        dimension.set("tier")

        // Add premium SDK only for paid flavor
        dependency("implementation", "com.example:premium-sdk:1.0.0")
    }
}
```

## Per-Module Overrides

Modules can override the default configuration if needed:

```kotlin
// In a specific module's build.gradle.kts
plugins {
    id("org.convention.kmp.library")
}

kmpFlavors {
    // Override or extend the default configuration
    buildConfig {
        className.set("ModuleSpecificConfig")

        // Add module-specific fields
        buildConfigField("API_ENDPOINT", "https://api.example.com")
    }
}
```

## Source Set Structure

After applying the plugin, create flavor-specific source directories:

```
module/
└── src/
    ├── commonMain/          # Shared code (all flavors)
    ├── commonDemo/          # Demo-specific shared code
    ├── commonProd/          # Prod-specific shared code
    ├── androidMain/         # Android platform code
    ├── androidDemo/         # Android demo code
    ├── androidProd/         # Android prod code
    ├── iosMain/             # iOS platform code
    ├── iosDemo/             # iOS demo code
    └── iosProd/             # iOS prod code
```

Use the `kmpFlavorInit` task to create these directories:

```bash
./gradlew :module:kmpFlavorInit
```

## Switching Variants

### Via Gradle Property

```bash
./gradlew build -PkmpFlavor=prod
```

### Via gradle.properties

```properties
kmpFlavor=demo
```

### Via DSL (Convention Plugin)

```kotlin
extension.apply {
    activeFlavor.set("prod")
}
```

## Real-World Example

See the complete integration in:
- [kmp-project-template](https://github.com/openMF/kmp-project-template) - Full convention plugin setup
- [samples/kmp-project-template](https://github.com/MobileByteLabs/kmp-product-flavors/tree/main/samples/kmp-project-template) - Sample in this repository

## Best Practices

1. **Single Source of Truth**: Define all flavors in `KmpFlavors.kt`
2. **Consistent Naming**: Use lowercase for flavor names (`demo`, not `Demo`)
3. **Default Selection**: Always mark one flavor per dimension as default
4. **Minimal Overrides**: Only override at module level when absolutely necessary
5. **Use BuildConfig**: Leverage generated constants instead of runtime checks
