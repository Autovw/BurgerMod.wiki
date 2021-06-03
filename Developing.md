### Developing with the Burger Mod.

This is a short guide for mod developers.
For example: If you want to test compatibility, create an add-on etc.

First we need to add some code to the ``build.gradle``
```gradle
repositories {
    maven {
        url = "https://www.cursemaven.com"
    }
}

//file_id
//1.5.0-1.16.4: 3330491
//1.5.0-1.15.2: 3330489
//1.5.0-1.12.2: 3330488

dependencies {
    compile fg.deobf('curse.maven:burgermod-483758:<file_id>')
}
```

More information about adding a Cursemaven project to the ``build.gradle`` can be found [here!](https://www.cursemaven.com)

When creating an add-on for the Burger Mod you will also need to add some code to your ``mods.toml``
```toml
[[dependencies.<your_mod_id>]]
    modId="burgermod"
    mandatory=true #or false
    #minimum and maximum version of the Burger Mod needed.
    versionRange="[1.5.0,)"
    #if you want the Burger Mod to be loaded before/after your mod change "NONE" to "BEFORE" or "AFTER"
    ordering="NONE"
    side="BOTH"
```

More information about the ``mods.toml`` can be found [here!](https://mcforge.readthedocs.io/en/latest/gettingstarted/structuring/)

#### The source code of the mod can be found [here!](https://github.com/Autovw/BurgerMod)