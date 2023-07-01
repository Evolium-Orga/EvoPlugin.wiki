This page is about using Evolium API in your own plugin, to either let other plugins use your plugin.

Please note, that the examples in this page are only available for EvoPlugin 2.0-SNAPSHOT or higher!

# First steps

Before you can actually make use of EvoPlugin, you first have to import it into your project.

## Import with Gradle

To import EvoPlugin, simply add the following code to your pom.xml
```gradle
repositories {
    maven { url = uri("https://repo.repsy.io/mvn/palmus/evoplugin") }

    mavenCentral()
}

dependencies {
    implementation("fr.palmus.evoplugin:EvoPlugin:[VERSION]")
}
```

You have to replace [VERSION] with the last version avalaible of the EvoPlugin ( Currently 1.0 )

## Access to EvoPlugin

EvoPlugin Allow you to get the instance of an existing Player and get data about it we we'll see how to do that in the next pages

