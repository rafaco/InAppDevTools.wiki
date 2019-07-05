

### Exclude modules from plugin <a name="modules"/>
By default Gradle apply our plugins to every module and we will gather and include build info, sources and resources for each of them.
To exclude some of your modules you need to disable the default behavior of applying our plugin immediately in the root build.gradle
If your project have additional modules, you can decide witch one will run our plugin to collect build info, sources and resources. To do so, you need to disable the default behavior using "apply false" in the root build.gradle:

```gradle
plugins {
    id "es.rafaco.inappdevtools" version "[PLUGIN_VERSION]" apply false
}
```
And then manually apply our plugin in the build.gradle of every desired module, including the main one (app):

```gradle
apply plugin: 'es.rafaco.inappdevtools'
```