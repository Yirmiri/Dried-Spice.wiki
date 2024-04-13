## Repositories

```repositories {
    maven { url = 'https://repo.spongepowered.org/repository/maven-public/' }
    maven { url "https://www.cursemaven.com" }
    maven { url "https://modmaven.k-4u.nl" }
    maven { url = "https://maven.blamejared.com/" }
}```

## Dependencies for ForgeGradle

```dependencies {
    compileOnly fg.deobf("curse.maven:tipsylib-${tipsylib_version}")
    runtimeOnly fg.deobf("curse.maven:tipsylib-${tipsylib_version}")
}```

## Versions
A list of TipsyLib versions can be [found here](https://www.curseforge.com/minecraft/mc-mods/tipsylib/files/all?page=1&pageSize=20)
The version properties can be set in ```gradle.properties```, although not required it is recommended.

Here is an example of the properties being set for v1.0.1 in ```gradle.properties```
```tipsylib_version=880879:5253649
tipsylib_version_range=[1.0.1,)```

```tipsylib_version_range``` is used in ```mods.toml``` to set TipsyLib as a dependency