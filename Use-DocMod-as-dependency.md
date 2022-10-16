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
Replace `<mc-version>` by the version of minecraft : `1.19.2`
And replace also `<docmod-version>` by the version of the mod that you want to use.
For instance : `5.0`
```gradle
dependencies {
    implementation fg.deobf("com.ninedocteur.docmod:docmod-<mc-version>:<docmod-version>")
}

```

That's it!