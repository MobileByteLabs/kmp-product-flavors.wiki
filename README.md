# Documentation index — kmp-product-flavors

Curated entry point. Find the right doc per topic instead of crawling the full `docs/` tree.

## Start here

| Doc | What it covers |
|---|---|
| [`QUICKSTART.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/QUICKSTART) | 5-minute onboarding. Plugin declaration → first variant compilation. |
| [`REFERENCE.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/REFERENCE) | Complete `kmpFlavors { }` DSL reference. Every property + DSL method with stability bucket + default + example. |

## Deep-dive guides

| Doc | What it covers |
|---|---|
| [`MATRIX_MODE.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/MATRIX_MODE) | Matrix-mode deep dive — `buildMatrix.set(true)`, per-variant compilations, the `variants` public API. |
| [`PUBLISHING.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/PUBLISHING) | Per-variant publishing — Maven Central, classifier-tagged artefacts, XCFramework, SPM, npm, Sonatype Snapshots channel. |
| [`PRODUCT_FLAVORS.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/PRODUCT_FLAVORS) | Flavor + flavor-dimension semantics. |
| [`BUILD_VARIANTS.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/BUILD_VARIANTS) | Build-type axis + variant resolution. |
| [`VARIANT_FILTERS.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/VARIANT_FILTERS) | `variantFilter { … }` DSL — AGP-shaped filtering. |
| [`VARIANT_DEPENDENCY_EXCLUDES.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/VARIANT_DEPENDENCY_EXCLUDES) | Variant-conditional `dependencies { exclude(...) }`. |
| [`COMPOSE_HOT_RELOAD.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/COMPOSE_HOT_RELOAD) | Per-variant Compose hot-reload (Option A shipped; Option B-workaround via `switchVariantAndReload`). |
| [`IOS_DISTRIBUTION.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/IOS_DISTRIBUTION) | iOS framework distribution patterns. |
| [`KMP_PROJECT_TEMPLATE_INTEGRATION.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/KMP_PROJECT_TEMPLATE_INTEGRATION) | Integration guide for `openMF/kmp-project-template` adopters. |

## Operational guides

| Doc | What it covers |
|---|---|
| [`RELEASE.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/RELEASE) | End-to-end release cascade. SemVer-pre-release-aware bumping, pre-release flag auto-detection, cron auto-merge safety-net. |
| [`ROLLBACK.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/ROLLBACK) | Plugin version rollback procedure. |
| [`ERROR_CODES.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/ERROR_CODES) | Complete `KMPF-V<NN>` catalogue with severity + fix steps. |
| [`v2.4-BETA-TESTING.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/v2.4-BETA-TESTING) | One-page guide for piloting `2.4.0-beta` on a real consumer project. Required path to `v2.4.0` GA. |

## Migration

| Doc | What it covers |
|---|---|
| [`MIGRATION_v1_to_v2.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/MIGRATION_v1_to_v2) | v1.x → v2.x migration. **Critical pre-2026-11-14**: v1.x compat shim removal expires after that date per RFC §3 Q15. |
| [`MIGRATION_v2.0_to_v2.4.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/MIGRATION_v2.0_to_v2.4) | Point-release diffs across the 2.x cycle. |
| [`MIGRATION_v2.4_TO_v2.5.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/MIGRATION_v2.4_TO_v2.5) | Multi-dim DSL + 9-target coverage + BuildKonfig expansion. |
| [`MIGRATION_v2.5_TO_v2.6.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/MIGRATION_v2.5_TO_v2.6) | KMP↔AGP variantFilter parity + stability tier reshuffle. |
| [`MIGRATION_v2.6_TO_v2.7.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/MIGRATION_v2.6_TO_v2.7) | AGP 9.2.1 support + 100% coverage. Opens with "You do not need to migrate." |
| [`MIGRATION_v2.7_TO_v2.8.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/MIGRATION_v2.7_TO_v2.8) | **AGP 9.2.1+ floor cut.** AGP 8.x consumers MUST migrate. Step-by-step + validator codes + rollback. |

## Design context

| Doc | What it covers |
|---|---|
| [`RFC-v2.0-per-variant-compilation.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/RFC-v2.0-per-variant-compilation) | v2.0 RFC — per-variant Kotlin compilation matrix design. |
| [`AGP_SUPPORT.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/AGP_SUPPORT) | AGP 9.2.1+ floor contract. Rationale, version table, retired `agp-matrix-compat.yml` workflow. |
| [`LEARNINGS.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/LEARNINGS) | Execution-discovered locked contracts L1–L5 — AGP propagation timing / reflective setter contract / RuntimeApi codegen-host election / KGP single-axis source set / reflection-safe Android template. AGP 9 breaking-change index. |
| [`AGP_9_MIGRATION_NOTES.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/AGP_9_MIGRATION_NOTES) | Consumer-side AGP 9 cookbook — `CommonExtension` type-param drop, dataBinding deprecation, `com.android.kotlin.multiplatform.library` adoption, dependencyGuard workaround. |

## Quick lookup

**"How do I…?"**

- **…publish a snapshot of my work-in-progress branch?** → [`PUBLISHING.md` "Snapshot channel"](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/PUBLISHING#snapshot-channel-v23)
- **…switch the active variant without restarting Gradle?** → [`COMPOSE_HOT_RELOAD.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/COMPOSE_HOT_RELOAD) + `./gradlew switchVariantAndReload --to=<v>`
- **…strip a dep from one variant only?** → [`VARIANT_DEPENDENCY_EXCLUDES.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/VARIANT_DEPENDENCY_EXCLUDES)
- **…understand a `KMPF-V…` warning?** → [`ERROR_CODES.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/ERROR_CODES)
- **…cut a v2.x.0 release?** → [`RELEASE.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/RELEASE)
- **…migrate from v1.x?** → [`MIGRATION_v1_to_v2.md`](https://github.com/MobileByteLabs/kmp-product-flavors/wiki/MIGRATION_v1_to_v2)
