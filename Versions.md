# Maven repositories

For all versions, you will need to add my repo:

```groovy
repositories {
    maven { url = "https://repo.repsy.io/kr1v/maven/" }
}
```

Then, for 1.20.5 and newer, add Sakura-Ryoko's maven:

`maven { url = "https://masa.dy.fi/maven/sakura-ryoko/" }`

For the others, add Masa's maven:

`maven { url = "https://masa.dy.fi/maven/" }`

For 1.21.11 and above, you will also need Fallen Breath's maven (for conditional mixin):

`maven { url = "https://maven.fallenbreath.me/releases" }`

# MaLiLib API versions

Add MaLiLib API to your dependencies, like so:

```groovy
dependencies {
    modImplementation "net.kr1v:malilib-api:${project.malilib_api_version}"
    annotationProcessor "net.kr1v:malilib-api-processor:1.0.0" // this version is unlikely to ever change, and if it does, this page will be updated accordingly
}
```

Then, in your gradle.properties file, add `malilib_api_version` according to this (replace `(latest version)` with the current latest MaLiLib API version):
```
26.3:             (latest version)-26.3
26.2:             (latest version)-26.2
26.1   - 26.1.2:  (latest version)-26.1
1.21.11:          (latest version)-1.21.11
1.21.9 - 1.21.10: (latest version)-1.21.10
1.21.6 - 1.21.8:  (latest version)-1.21.8
1.21.2 - 1.21.5:  (latest version)-1.21.5
1.21   - 1.21.1:  (latest version)-1.21
1.20.6:           (latest version)-1.20.6
1.20.5:           (latest version)-1.20.5
1.20.3 - 1.20.4:  (latest version)-1.20.4
1.20.2:           (latest version)-1.20.2
1.20   - 1.20.1:  (latest version)-1.20.1
1.18   - 1.19.4:  (latest version)-1.19.4
1.17   - 1.17.1:  (latest version)-1.17.1
1.16   - 1.16.5:  (latest version)-1.16.5
1.14   - 1.15.2:  (latest version)-1.15.2
```

# MaLiLib versions

For 1.20.5 through 26.1, look in [Sakura's maven](https://masa.dy.fi/maven/sakura-ryoko/fi/dy/masa/malilib/) and find a matching version.<br>
For example, for 1.21.1 you would add `modImplementation "fi.dy.masa.malilib:malilib-fabric-1.21:0.21.10"` to your dependencies block

For 1.20.4 and below, look in [Masa's maven](https://masa.dy.fi/maven/fi/dy/masa/malilib/) and find a matching version.<br>
For example, for 1.20.1 you would add `modImplementation "fi.dy.masa.malilib:malilib-fabric-1.20.1:0.16.2"` to your dependencies block