# Source Sets

The KMP Product Flavors plugin creates and wires source sets for each flavor and platform combination.

## Source Set Hierarchy

### Basic Structure

```
src/
├── commonMain/              # All variants, all platforms
├── commonTest/              # Tests for all variants
│
├── commonFree/              # Free tier (all platforms)
├── commonPaid/              # Paid tier (all platforms)
├── commonDev/               # Dev environment (all platforms)
├── commonProd/              # Prod environment (all platforms)
│
├── androidMain/             # Android (all flavors)
├── androidFree/             # Android + Free
├── androidPaid/             # Android + Paid
│
├── iosMain/                 # iOS (all flavors)
├── iosFree/                 # iOS + Free
├── iosPaid/                 # iOS + Paid
│
├── desktopMain/             # Desktop/JVM (all flavors)
├── desktopFree/             # Desktop + Free
└── desktopPaid/             # Desktop + Paid
```

### With Intermediate Source Sets

When `createIntermediateSourceSets.set(true)`:

```
src/
├── commonMain/
│   ├── nativeMain/          # All native targets (iOS, macOS, Linux, etc.)
│   │   ├── iosMain/
│   │   ├── macosMain/
│   │   └── linuxMain/
│   └── webMain/             # All web targets
│       ├── jsMain/
│       └── wasmJsMain/
```

---

## How Source Sets Are Wired

### DependsOn Relationships

The plugin automatically sets up `dependsOn` relationships:

```
commonFree dependsOn commonMain
androidFree dependsOn androidMain
androidFree dependsOn commonFree
iosFree dependsOn iosMain
iosFree dependsOn commonFree
```

### Visual Hierarchy

```
                    commonMain
                   /    |    \
            commonFree  |  commonPaid
           /    |    \  |  /    |    \
   androidFree iosFree desktopFree ...
```

---

## Creating Source Directories

### Manual Creation

```bash
# Common flavor source sets
mkdir -p src/commonFree/kotlin/com/example/free
mkdir -p src/commonPaid/kotlin/com/example/paid
mkdir -p src/commonDev/kotlin/com/example/dev
mkdir -p src/commonProd/kotlin/com/example/prod

# Platform + Flavor combinations
mkdir -p src/androidFree/kotlin/com/example/android/free
mkdir -p src/iosFree/kotlin/com/example/ios/free
mkdir -p src/desktopFree/kotlin/com/example/desktop/free
```

### IDE Recognition

The plugin registers all source directories with the IDE, so:
- Code completion works across flavor source sets
- Refactoring recognizes all flavors
- Navigation works between flavor-specific code

---

## Source Set Naming Convention

| Pattern | Example | Description |
|---------|---------|-------------|
| `common<Flavor>` | `commonFree` | Flavor code for all platforms |
| `<platform><Flavor>` | `androidFree` | Flavor code for specific platform |
| `common<Env>` | `commonDev` | Environment code for all platforms |
| `<platform><Env>` | `iosDev` | Environment code for specific platform |

---

## Example: Free vs Paid Implementation

### Common Interface (commonMain)

```kotlin
// src/commonMain/kotlin/com/example/FeatureManager.kt
expect class FeatureManager {
    fun getMaxItems(): Int
    fun isAdEnabled(): Boolean
}
```

### Free Implementation (commonFree)

```kotlin
// src/commonFree/kotlin/com/example/FeatureManager.kt
actual class FeatureManager {
    actual fun getMaxItems(): Int = 10
    actual fun isAdEnabled(): Boolean = true
}
```

### Paid Implementation (commonPaid)

```kotlin
// src/commonPaid/kotlin/com/example/FeatureManager.kt
actual class FeatureManager {
    actual fun getMaxItems(): Int = 1000
    actual fun isAdEnabled(): Boolean = false
}
```

---

## Platform-Specific Flavor Code

### Android-Specific Free Code

```kotlin
// src/androidFree/kotlin/com/example/android/AdInitializer.kt
package com.example.android

import android.content.Context

object AdInitializer {
    fun initialize(context: Context) {
        // Initialize ad SDK for free tier on Android
        MobileAds.initialize(context)
    }
}
```

### iOS-Specific Free Code

```kotlin
// src/iosFree/kotlin/com/example/ios/AdInitializer.kt
package com.example.ios

object AdInitializer {
    fun initialize() {
        // Initialize ad SDK for free tier on iOS
        GADMobileAds.sharedInstance().start()
    }
}
```

---

## Intermediate Source Sets

### nativeMain

Shared code for all native targets:

```kotlin
// src/nativeMain/kotlin/com/example/NativeHelper.kt
package com.example

import kotlinx.cinterop.*

object NativeHelper {
    fun getSystemInfo(): String {
        // Native-specific implementation
        return memScoped {
            // ...
        }
    }
}
```

### webMain

Shared code for JS and WASM:

```kotlin
// src/webMain/kotlin/com/example/WebHelper.kt
package com.example

import kotlinx.browser.document

object WebHelper {
    fun updateDom(elementId: String, content: String) {
        document.getElementById(elementId)?.innerHTML = content
    }
}
```

---

## Resources

Each source set can have its own resources:

```
src/
├── commonMain/resources/           # Shared resources
├── commonFree/resources/           # Free tier resources
│   └── free_config.json
├── commonPaid/resources/           # Paid tier resources
│   └── premium_config.json
├── androidFree/resources/          # Android + Free resources
│   └── res/values/strings.xml
└── iosFree/resources/              # iOS + Free resources
    └── Info.plist
```

---

## Best Practices

### 1. Minimize Flavor Code

Put shared code in `commonMain`. Only put truly flavor-specific code in flavor source sets.

```kotlin
// ❌ Don't duplicate logic
// src/commonFree/kotlin/Api.kt
class Api { /* full implementation */ }

// src/commonPaid/kotlin/Api.kt
class Api { /* same implementation */ }

// ✅ Do use expect/actual
// src/commonMain/kotlin/Api.kt
class Api(private val config: Config) { /* shared logic */ }

// src/commonFree/kotlin/Config.kt
val defaultConfig = Config(maxItems = 10)

// src/commonPaid/kotlin/Config.kt
val defaultConfig = Config(maxItems = 1000)
```

### 2. Use BuildConfig for Simple Values

For compile-time constants, prefer BuildConfig over source sets:

```kotlin
// ✅ Good - use BuildConfig
if (FlavorConfig.IS_PREMIUM) {
    showPremiumFeatures()
}

// ❌ Avoid - unnecessary source set code
// src/commonFree/kotlin/FeatureFlags.kt
object FeatureFlags { val isPremium = false }
```

### 3. Platform Differences vs Flavor Differences

- Use `expect/actual` for **platform** differences
- Use flavor source sets for **business logic** differences

```kotlin
// Platform difference (expect/actual)
expect fun getPlatformName(): String

// Flavor difference (source sets)
// commonFree: class AdManager { fun showAd() { ... } }
// commonPaid: class AdManager { fun showAd() { /* no-op */ } }
```

---

## See Also

- [Configuration](Configuration) - DSL reference
- [BuildConfig](BuildConfig) - Generated constants
- [Build Variants](Build-Variants) - Variant matrix
