# Build Variants

KMP Product Flavors generates a **2^n matrix** of build variants, similar to Android's product flavors.

## How Variants Are Generated

With multiple flavor dimensions, the plugin creates a cartesian product:

### Example: 2 Dimensions × 2 Flavors Each = 4 Variants

```kotlin
flavorDimensions {
    register("tier")        // free, paid
    register("environment") // dev, prod
}
```

| Variant | Tier | Environment |
|---------|------|-------------|
| `freeDev` | free | dev |
| `freeProd` | free | prod |
| `paidDev` | paid | dev |
| `paidProd` | paid | prod |

### Example: 2 × 3 = 6 Variants

```kotlin
flavorDimensions {
    register("tier")        // free, paid
    register("environment") // dev, staging, prod
}
```

| Variant | Tier | Environment |
|---------|------|-------------|
| `freeDev` | free | dev |
| `freeStaging` | free | staging |
| `freeProd` | free | prod |
| `paidDev` | paid | dev |
| `paidStaging` | paid | staging |
| `paidProd` | paid | prod |

## Switching Between Variants

### Method 1: Command Line Property (Recommended for CI)

```bash
# Build with specific variant
./gradlew build -PkmpFlavor=paidProd

# Run tests with variant
./gradlew test -PkmpFlavor=freeDev

# Assemble specific variant
./gradlew assemble -PkmpFlavor=freeStaging
```

### Method 2: gradle.properties (Default for Development)

```properties
# gradle.properties
kmpFlavor=freeDev
```

### Method 3: DSL (Hardcoded)

```kotlin
kmpFlavors {
    activeFlavor.set("paidProd")
}
```

### Method 4: IDE Run Configurations

Generate run configurations for each variant:

```bash
./gradlew generateRunConfigurations
```

This creates `.run/*.run.xml` files that appear in your IDE's run dropdown:

- `sample [freeDev]`
- `sample [freeProd]`
- `sample [paidDev]`
- `sample [paidProd]`
- `sample [List Flavors]`

**Restart your IDE** or **sync Gradle** to see the new configurations.

## Listing Available Variants

```bash
./gradlew listFlavors
```

Output:
```
╭──────────────────────────────────────────────────────────────╮
│                    KMP Flavor Variants                       │
├──────────────────────────────────────────────────────────────┤
│ Dimensions:                                                  │
│   • tier (priority: 0)                                       │
│   • environment (priority: 1)                                │
├──────────────────────────────────────────────────────────────┤
│ Platforms: android, ios, desktop                             │
├──────────────────────────────────────────────────────────────┤
│ Variant        │ Flavors         │ Status                    │
│ freeDev        │ free, dev       │ ✓ ACTIVE                  │
│ freeStaging    │ free, staging   │                           │
│ freeProd       │ free, prod      │                           │
│ paidDev        │ paid, dev       │                           │
│ paidStaging    │ paid, staging   │                           │
│ paidProd       │ paid, prod      │                           │
╰──────────────────────────────────────────────────────────────╯
```

## Default Variant

The default variant is determined by combining the default flavor from each dimension:

```kotlin
flavors {
    register("free") {
        dimension.set("tier")
        isDefault.set(true)  // Default for "tier" dimension
    }
    register("paid") {
        dimension.set("tier")
    }
    register("dev") {
        dimension.set("environment")
        isDefault.set(true)  // Default for "environment" dimension
    }
    register("prod") {
        dimension.set("environment")
    }
}
```

**Default variant:** `freeDev` (free + dev)

## Priority and Variant Naming

The `priority` property controls the order of flavors in variant names:

```kotlin
flavorDimensions {
    register("tier") { priority.set(0) }       // First
    register("environment") { priority.set(1) } // Second
}
```

Result: `freeDev` (tier first, environment second)

If you swap priorities:
```kotlin
flavorDimensions {
    register("environment") { priority.set(0) } // First
    register("tier") { priority.set(1) }        // Second
}
```

Result: `devFree` (environment first, tier second)

## CI/CD Integration

### GitHub Actions Example

```yaml
jobs:
  build:
    strategy:
      matrix:
        flavor: [freeDev, freeProd, paidDev, paidProd]
    steps:
      - uses: actions/checkout@v4
      - name: Build ${{ matrix.flavor }}
        run: ./gradlew build -PkmpFlavor=${{ matrix.flavor }}
```

### Testing All Variants

```bash
# Script to build all variants
for flavor in freeDev freeProd paidDev paidProd; do
    echo "Building $flavor..."
    ./gradlew build -PkmpFlavor=$flavor
done
```

## Variant-Specific Configuration

Each variant merges BuildConfig fields from its component flavors:

```kotlin
// freeDev variant gets:
// - IS_PREMIUM=false, MAX_ITEMS=10 (from "free")
// - BASE_URL="https://dev-api.example.com" (from "dev")

// paidProd variant gets:
// - IS_PREMIUM=true, MAX_ITEMS=1000 (from "paid")
// - BASE_URL="https://api.example.com" (from "prod")
```

## See Also

- [IDE Integration](IDE-Integration) - Run configurations in detail
- [Source Sets](Source-Sets) - How source sets map to variants
- [BuildConfig](BuildConfig) - Generated constants
