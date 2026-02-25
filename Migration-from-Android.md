# Migration from Android

If you're familiar with Android's product flavors, this guide helps you migrate to KMP Product Flavors.

## Comparison Table

| Feature | Android Gradle Plugin | KMP Product Flavors |
|---------|----------------------|---------------------|
| Flavor dimensions | `flavorDimensions` | `flavorDimensions { }` |
| Flavor definition | `productFlavors { }` | `flavors { }` |
| BuildConfig | Auto-generated Java | Kotlin object |
| Build types | debug/release | Via environment dimension |
| Variant selection | Build Variants panel | `-PkmpFlavor=<variant>` |
| Source sets | `src/<flavor>/java` | `src/common<Flavor>/kotlin` |
| Resource merging | Automatic | Manual (per source set) |
| Platforms | Android only | All KMP targets |

---

## Side-by-Side Examples

### Flavor Dimensions

**Android:**
```groovy
android {
    flavorDimensions "tier", "environment"
}
```

**KMP:**
```kotlin
kmpFlavors {
    flavorDimensions {
        register("tier") { priority.set(0) }
        register("environment") { priority.set(1) }
    }
}
```

### Flavor Definition

**Android:**
```groovy
android {
    productFlavors {
        free {
            dimension "tier"
            buildConfigField "boolean", "IS_PREMIUM", "false"
            buildConfigField "int", "MAX_ITEMS", "10"
        }
        paid {
            dimension "tier"
            buildConfigField "boolean", "IS_PREMIUM", "true"
            buildConfigField "int", "MAX_ITEMS", "1000"
        }
    }
}
```

**KMP:**
```kotlin
kmpFlavors {
    flavors {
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
    }
}
```

### BuildConfig Access

**Android (Java):**
```java
if (BuildConfig.IS_PREMIUM) {
    showPremiumFeatures();
}
String url = BuildConfig.BASE_URL;
```

**KMP (Kotlin):**
```kotlin
if (FlavorConfig.IS_PREMIUM) {
    showPremiumFeatures()
}
val url = FlavorConfig.BASE_URL
```

---

## Key Differences

### 1. Build Types vs Environment Dimension

Android has separate build types (debug/release). In KMP, represent this with an environment dimension:

**Android:**
```groovy
android {
    buildTypes {
        debug {
            buildConfigField "boolean", "DEBUG", "true"
        }
        release {
            buildConfigField "boolean", "DEBUG", "false"
        }
    }
}
```

**KMP:**
```kotlin
kmpFlavors {
    flavorDimensions {
        register("environment") { priority.set(1) }
    }
    flavors {
        register("dev") {
            dimension.set("environment")
            isDefault.set(true)
            buildConfigField("Boolean", "DEBUG", "true")
        }
        register("prod") {
            dimension.set("environment")
            buildConfigField("Boolean", "DEBUG", "false")
        }
    }
}
```

### 2. Source Set Location

**Android:**
```
app/src/
├── main/java/
├── free/java/         # Flavor source
├── paid/java/
├── debug/java/        # Build type source
└── release/java/
```

**KMP:**
```
shared/src/
├── commonMain/kotlin/      # All variants
├── commonFree/kotlin/      # Free tier (all platforms)
├── commonPaid/kotlin/      # Paid tier (all platforms)
├── androidMain/kotlin/     # Android (all flavors)
├── androidFree/kotlin/     # Android + Free
└── iosMain/kotlin/         # iOS (all flavors)
```

### 3. Variant Selection

**Android (IDE):**
- Use Build Variants panel
- Click dropdown → select variant

**KMP (Command Line):**
```bash
./gradlew build -PkmpFlavor=paidProd
```

**KMP (gradle.properties):**
```properties
kmpFlavor=freeDev
```

**KMP (IDE Run Configurations):**
```bash
./gradlew generateRunConfigurations
# Then use IDE run dropdown
```

### 4. Application ID Suffix

**Android:**
```groovy
productFlavors {
    free {
        applicationIdSuffix ".free"
    }
}
```

**KMP:**
```kotlin
flavors {
    register("free") {
        applicationIdSuffix.set(".free")
    }
}
```

Note: `applicationIdSuffix` is stored but you need to apply it manually in your Android configuration.

---

## Migration Steps

### Step 1: Add KMP Plugin

```kotlin
// build.gradle.kts
plugins {
    kotlin("multiplatform")
    id("io.github.mobilebytelabs.kmp-product-flavors") version "<version>"
}
```

### Step 2: Convert Dimensions

```kotlin
// From Android
android {
    flavorDimensions "tier", "environment"
}

// To KMP
kmpFlavors {
    flavorDimensions {
        register("tier") { priority.set(0) }
        register("environment") { priority.set(1) }
    }
}
```

### Step 3: Convert Flavors

```kotlin
// From Android
productFlavors {
    free {
        dimension "tier"
        buildConfigField "boolean", "IS_PREMIUM", "false"
    }
}

// To KMP
flavors {
    register("free") {
        dimension.set("tier")
        isDefault.set(true)
        buildConfigField("Boolean", "IS_PREMIUM", "false")
    }
}
```

### Step 4: Move Source Code

```bash
# Move Android flavor code to common flavor source sets
mv app/src/free/java/com/example/FeatureManager.java \
   shared/src/commonFree/kotlin/com/example/FeatureManager.kt

# Convert Java to Kotlin if needed
```

### Step 5: Update Imports

```kotlin
// From Android
import com.example.BuildConfig

// To KMP
import com.example.FlavorConfig
```

### Step 6: Update CI

```yaml
# From Android
- run: ./gradlew assembleFreeDebug

# To KMP
- run: ./gradlew build -PkmpFlavor=freeDev
```

---

## What's Different

### No Automatic DEBUG Field

Android auto-generates `BuildConfig.DEBUG`. In KMP, add it explicitly:

```kotlin
flavors {
    register("dev") {
        buildConfigField("Boolean", "DEBUG", "true")
    }
    register("prod") {
        buildConfigField("Boolean", "DEBUG", "false")
    }
}
```

### No Automatic Version Fields

Android auto-generates `VERSION_CODE` and `VERSION_NAME`. In KMP, add manually:

```kotlin
kmpFlavors {
    flavors {
        // Add to all flavors or use a shared approach
        register("free") {
            buildConfigField("Int", "VERSION_CODE", "1")
            buildConfigField("String", "VERSION_NAME", "\"1.0.0\"")
        }
    }
}
```

Or use Gradle properties:

```kotlin
val versionCode: String by project
val versionName: String by project

kmpFlavors {
    flavors {
        register("free") {
            buildConfigField("Int", "VERSION_CODE", versionCode)
            buildConfigField("String", "VERSION_NAME", "\"$versionName\"")
        }
    }
}
```

### No Resource Merging

Android merges resources from flavor directories. In KMP, manage resources per source set:

```
src/
├── commonMain/resources/
├── commonFree/resources/
│   └── free_config.json
├── androidMain/resources/
│   └── res/values/strings.xml
└── androidFree/resources/
    └── res/values/strings.xml  # Overrides for free
```

---

## Common Migration Issues

### Issue: BuildConfig Not Found

**Problem:**
```
Unresolved reference: BuildConfig
```

**Solution:**
```kotlin
// Ensure BuildConfig generation is enabled
kmpFlavors {
    generateBuildConfig.set(true)
    buildConfigPackage.set("com.example.app")
}

// Update import
import com.example.app.FlavorConfig  // Not BuildConfig
```

### Issue: Wrong Variant Building

**Problem:** Always builds default variant

**Solution:**
```bash
# Explicitly set flavor
./gradlew build -PkmpFlavor=paidProd

# Or set in gradle.properties
echo "kmpFlavor=paidProd" >> gradle.properties
```

### Issue: Source Set Not Recognized

**Problem:** IDE doesn't recognize flavor source set

**Solution:**
1. Sync Gradle
2. Ensure directory exists: `src/commonFree/kotlin/`
3. Check flavor is registered in `flavors { }`

---

## See Also

- [Getting Started](Getting-Started) - Fresh setup guide
- [Configuration](Configuration) - Full DSL reference
- [Build Variants](Build-Variants) - Variant matrix
