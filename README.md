# Documentation index — kmp-product-flavors

Curated entry point. Find the right doc per topic instead of crawling the full `docs/` tree.

## Start here

| Doc | What it covers |
|---|---|
| [`QUICKSTART.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/QUICKSTART) | 5-minute onboarding. Plugin declaration → first variant compilation. |
| [`CONSUMER_GUIDE.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/CONSUMER_GUIDE) | Why the plugin exists, when (and when not) to adopt it, BuildConfig patterns, anti-patterns, and signing DSL narrative. |
| [`REFERENCE.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/REFERENCE) | Complete `kmpFlavors { }` DSL reference. Every property + DSL method with stability bucket + default + example. |

## Deep-dive guides

| Doc | What it covers |
|---|---|
| [`MATRIX_MODE.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/MATRIX_MODE) | Matrix-mode deep dive — `buildMatrix.set(true)`, per-variant compilations, the `variants` public API. |
| [`PUBLISHING.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/PUBLISHING) | Per-variant publishing — Maven Central, classifier-tagged artefacts, XCFramework, SPM, npm, Sonatype Snapshots channel. |
| [`PRODUCT_FLAVORS.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/PRODUCT_FLAVORS) | Flavor + flavor-dimension semantics. |
| [`BUILD_VARIANTS.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/BUILD_VARIANTS) | Build-type axis + variant resolution. |
| [`MULTI_DIM_GUIDE.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/MULTI_DIM_GUIDE) | Multi-dimensional flavor authoring + 2^n variant matrix. |
| [`VARIANT_FILTERS.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/VARIANT_FILTERS) | `variantFilter { … }` DSL — AGP-shaped filtering. |
| [`VARIANT_DEPENDENCY_EXCLUDES.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/VARIANT_DEPENDENCY_EXCLUDES) | Variant-conditional `dependencies { exclude(...) }`. |
| [`COMPOSE_HOT_RELOAD.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/COMPOSE_HOT_RELOAD) | Per-variant Compose hot-reload (Option A shipped; Option B-workaround via `switchVariantAndReload`). |
| [`CONDITIONAL_TARGETS.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/CONDITIONAL_TARGETS) | Conditional KMP target sets per variant via `variantFilter { excludeTargets() }`. |
| [`IOS_DISTRIBUTION.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/IOS_DISTRIBUTION) | iOS framework distribution patterns. |
| [`SUPPORTED_TARGETS.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/SUPPORTED_TARGETS) | Per-target coverage matrix. |
| [`SOURCE_SET_DISCIPLINE.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/SOURCE_SET_DISCIPLINE) | Single-axis `{F}Main` source set model + KGP rationale. |
| [`KMP_AGP_PARITY.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/KMP_AGP_PARITY) | KMP↔AGP variantFilter parity contract. |
| [`KMP_PROJECT_TEMPLATE_INTEGRATION.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/KMP_PROJECT_TEMPLATE_INTEGRATION) | Integration guide for `openMF/kmp-project-template` adopters. |

## Integration guides

| Doc | What it covers |
|---|---|
| [`ANALYTICS_INTEGRATION.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/ANALYTICS_INTEGRATION) | `analytics { customTag() }` per-variant tags. |
| [`DI_INTEGRATION.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/DI_INTEGRATION) | `di { koin { variantModule() } }` per-variant Koin modules. |
| [`NETWORK_CONFIG.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/NETWORK_CONFIG) | `buildKonfig { network { baseUrl() } }` per-variant Ktor base URLs. |
| [`SECRETS_INTEGRATION.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/SECRETS_INTEGRATION) | Per-variant secrets via `buildKonfig { secret() }`. |

## Operational guides

| Doc | What it covers |
|---|---|
| [`RELEASE.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/RELEASE) | End-to-end release cascade. SemVer-pre-release-aware bumping, pre-release flag auto-detection, cron auto-merge safety-net. |
| [`ROLLBACK.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/ROLLBACK) | Plugin version rollback procedure. |
| [`ERROR_CODES.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/ERROR_CODES) | Complete `KMPF-V<NN>` catalogue with severity + fix steps. |
| [`COVERAGE_GUIDE.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/COVERAGE_GUIDE) | Kover line-coverage gate operating manual. |
| [`COVERAGE_DEEP_DIVE.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/COVERAGE_DEEP_DIVE) | Tier E sealed exclusion list rationale (contributor playbook). |

## Design context

| Doc | What it covers |
|---|---|
| [`RFC-v2.0-per-variant-compilation.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/RFC-v2.0-per-variant-compilation) | v2.0 RFC — per-variant Kotlin compilation matrix design. |
| [`AGP_SUPPORT.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/AGP_SUPPORT) | AGP 9.2.1+ floor contract. Rationale + version table. |
| [`LEARNINGS.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/LEARNINGS) | Execution-discovered locked contracts L1–L6 — AGP propagation timing / reflective setter contract / RuntimeApi codegen-host election / KGP single-axis source set / reflection-safe Android template / Phase 6 ↔ Phase 7 wiring ordering. |

## Quick lookup

**"How do I…?"**

- **…publish a snapshot of my work-in-progress branch?** → [`PUBLISHING.md` "Snapshot channel"](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/PUBLISHING#snapshot-channel-v23)
- **…switch the active variant without restarting Gradle?** → [`COMPOSE_HOT_RELOAD.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/COMPOSE_HOT_RELOAD) + `./gradlew switchVariantAndReload --to=<v>`
- **…strip a dep from one variant only?** → [`VARIANT_DEPENDENCY_EXCLUDES.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/VARIANT_DEPENDENCY_EXCLUDES)
- **…understand a `KMPF-V…` warning?** → [`ERROR_CODES.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/ERROR_CODES)
- **…cut a v2.x.0 release?** → [`RELEASE.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/RELEASE)
- **…check why coverage dropped?** → [`COVERAGE_DEEP_DIVE.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/COVERAGE_DEEP_DIVE)
