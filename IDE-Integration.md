# IDE Integration

KMP Product Flavors provides seamless integration with IntelliJ IDEA and Android Studio through auto-generated run configurations.

## Generating Run Configurations

Run the following command to generate IDE run configurations:

```bash
./gradlew generateRunConfigurations
```

This creates `.run/` directory with XML configuration files for each variant:

```
.run/
├── sample_freeDev.run.xml
├── sample_freeProd.run.xml
├── sample_paidDev.run.xml
├── sample_paidProd.run.xml
└── sample_listFlavors.run.xml
```

## Using Run Configurations

### Step 1: Generate Configurations

```bash
./gradlew generateRunConfigurations
```

### Step 2: Sync/Restart IDE

After generating, either:
- **Sync Gradle** (File → Sync Project with Gradle Files)
- Or **Restart IDE**

### Step 3: Select Configuration

The configurations appear in your IDE's run dropdown:

```
▼ Run Configurations
  ├── sample [freeDev]
  ├── sample [freeProd]
  ├── sample [paidDev]
  ├── sample [paidProd]
  └── sample [List Flavors]
```

### Step 4: Run

Click the **Run** button or press:
- **macOS**: `Ctrl+R`
- **Windows/Linux**: `Shift+F10`

## Configuration Details

Each generated configuration:

1. **Runs Gradle** with the specified flavor
2. **Passes `-PkmpFlavor=<variant>`** automatically
3. **Appears in IDE dropdown** for easy selection

### Example Configuration (XML)

```xml
<component name="ProjectRunConfigurationManager">
  <configuration name="sample [paidProd]" type="GradleRunConfiguration">
    <ExternalSystemSettings>
      <option name="externalProjectPath" value="$PROJECT_DIR$" />
      <option name="scriptParameters" value=":sample:assemble -PkmpFlavor=paidProd" />
      <option name="taskNames">
        <list>
          <option value=":sample:assemble" />
        </list>
      </option>
    </ExternalSystemSettings>
  </configuration>
</component>
```

## Customizing Run Configurations

### Custom Gradle Tasks

By default, configurations run `assemble`. You can customize this in your `build.gradle.kts`:

```kotlin
tasks.named<GenerateRunConfigurationsTask>("generateRunConfigurations") {
    gradleTasks.set(listOf("build", "test"))
}
```

### Regenerating After Changes

If you add new flavors, regenerate:

```bash
./gradlew generateRunConfigurations
```

## Comparison with Android Studio Build Variants

| Feature | Android Studio | KMP Product Flavors |
|---------|---------------|---------------------|
| Build Variants Panel | ✅ Built-in | ❌ Not available |
| Run Configurations | ✅ Auto-generated | ✅ Generated via task |
| Command Line | `-PbuildType=debug` | `-PkmpFlavor=freeDev` |
| gradle.properties | Not common | ✅ `kmpFlavor=freeDev` |

## Android Studio Specifics

### For Android Targets

If your project has `androidTarget()`, Android Studio's Build Variants panel will work for Android-specific builds, but KMP-wide flavor switching requires our run configurations.

### Recommended Workflow

1. Use **run configurations** for KMP-wide builds
2. Use **Build Variants panel** for Android-specific debugging
3. Use **command line** for CI/CD

## IntelliJ IDEA

IntelliJ IDEA doesn't have a Build Variants panel, so run configurations are the primary way to switch flavors:

1. Generate configurations: `./gradlew generateRunConfigurations`
2. Sync Gradle
3. Use the run dropdown

## Troubleshooting

### Configurations Not Appearing

1. Check `.run/` directory exists
2. Sync Gradle (File → Sync Project)
3. Restart IDE if needed
4. Ensure `.run/` is not in `.gitignore`

### Wrong Flavor Building

Verify the active configuration in the dropdown matches your intended flavor.

### Cleaning Up Old Configurations

```bash
rm -rf .run/
./gradlew generateRunConfigurations
```

## Best Practices

1. **Commit `.run/` to version control** so team members have configurations
2. **Regenerate after adding flavors** to keep configs in sync
3. **Use gradle.properties for default** to avoid specifying flavor every time
4. **Use run configs for quick switching** during development

## See Also

- [Build Variants](Build-Variants) - Understanding the variant matrix
- [Getting Started](Getting-Started) - Initial setup
