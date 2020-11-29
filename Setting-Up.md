# Gradle Build Script
You can setup the buildscript to include this mod via the following:
## Repository
```gradle
repositories {
    maven {
        //Location of the maven that hosts all of my mods.
    	url 'https://championash5357.github.io/ChampionAsh5357/projects/maven'
    }
}
```
## Forge Gradle 3 Dependencies
```gradle
dependencies {
    compileOnly fg.deobf("io.github.championash5357:entityarmormodels:${mc_version}-${mod_version}:api")
    runtimeOnly fg.deobf("io.github.championash5357:entityarmormodels:${mc_version}-${mod_version}")
}
```
> Note: Everything within these two blocks should be outside the `buildscript` block.

`${mc_version}` is the current Minecraft version (e.g. `1.16.3`).  
`${mod_version}` is the current mod version (e.g. `1.0.0.0`).  
## Disabling Refmaps in Runs
```gradle
...
runs {
    client {
        property 'mixin.env.disableRefMap', 'true'
        ...
    }
    ...
}
...
```
> Note: A list of more specific properties can be found [here](https://github.com/SpongePowered/Mixin/wiki/Mixin-Java-System-Properties)