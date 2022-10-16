# Use DocMod as dependency

It's very easy. Let's see!

## Step 1 : Add the official API of DocTeam as repository
Add this 3 lines into the repositories section.
```gradle
repositories {
    maven {
        url 'https://api.docteam.tk'
    }
}
```
## Step 2 : Select DocMod to use as an API
Replace `<mc-version>` by the version of minecraft : `docmod-1.19.2`
And replace also `<docmod-version>` by the version of the mod that you want to use.
For instance : `5.0`
If you want to see every versions of the mod: [go here.](https://api.docteam.tk/com/ninedocteur/docmod/)

```gradle
dependencies {
    implementation fg.deobf("com.ninedocteur.docmod:docmod-<mc-version>:<docmod-version>")
}

```

## Step 3: Add DocMod as dependency on your mod TOML file
If DocMod isn't present, forge will show an error message saying that DocMod is needed with version <...>.
Replace `<modid>` with your mod id.
Replace `<version>` with the version of the mod you'll use.

```toml
[[dependencies.<modid>]]
    modId="docmod"
    mandatory=true
    versionRange="[<version>,)"
    ordering="NONE"
    side="BOTH"
```
That's it!