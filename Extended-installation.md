

### Exclude modules from plugin <a name="modules"/>
By default Gradle apply our plugins to every module and we will gather and include build info, sources and resources for each one of them.

To exclude a modules you need to disable the default behaviour of applying our plugin immediately, using "apply false" in the root build.gradle:

```gradle
plugins {
    id "es.rafaco.inappdevtools" version "[PLUGIN_VERSION]" apply false
}
```
And then manually apply our plugin in the build.gradle of every desired module, including the main one (app):

```gradle
apply plugin: 'es.rafaco.inappdevtools'
```