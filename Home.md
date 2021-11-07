# Welcome to the Bo's Material Elements developer wiki!

This page gives you an overview what it takes to integration Bo's Material Elements (blocks and items) into your mod.

### 🗄️ Mod Dependency

Add the following lines to your **main/resources/META-INF/mods.toml** file:

```yaml
  [[dependencies.**REPLACE_WITH_YOUR_MOD_ID**]]
    modId="material_elements"
    mandatory=true
    # This version range declares a minimum of the current version up to but not including the next major version
    versionRange="[0.4.0,)"
    ordering="NONE"
    side="BOTH"
```

### 👾 Development Dependency

For an easier development workflow, you should at the following lines to your **build.gradle** file, which will automatically download Bo's Material Elements as dependency for your local development environment.

```java
// Curse Maven Plugin
repositories {
    maven {
        url "https://www.cursemaven.com"
        content {
            includeGroup "curse.maven"
        }
    }
}

dependencies {

    ...

    // Required: Bo's Material Elements (dev dependency)
    implementation fg.deobf("curse.maven:material_elements-541620:3517924")
}
```

⚠️ Please keep in mind that you need to update the file version from time to time. I will try to keep the latest version in this documentation part.