Standard user don't need to manually download or build our artifacts as they are available at public repositories preconfigured by Android Studio. Just follow the installation instructions in our [README](https://github.com/rafaco/InAppDevTools/blob/master/README.md#setup) to add our dependencies and rebuild your project.

Following instructions are for advanced user who want to apply changes to our source code, test them locally and send us a Pull Request. You will become a proper contributor and our community will be grateful to you for life! From small bug fixing to big new features.

## Open an issue (optional)

It's recommended, but not compulsory, to start creating an issue related to your plans, to let us know that you are going to work on it. It allow to sync our efforts and to avoid doing the same task twice. You could also receive helpful tips, recommendations and advises about the areas you are going to modify.

## Pull requests

Use a Pull Request to send us your changes and we will integrate them as soon as possible. 

Working on your first Pull Request? You can learn how from this *free* series, [How to Contribute to an Open Source Project on GitHub](https://egghead.io/series/how-to-contribute-to-an-open-source-project-on-github). Feel free to ask for help; everyone is a beginner at first 😸




## Building our project

### Project structure

All our artifacts are generated from the same Android Studio project [hosted in this repo](https://github.com/rafaco/InAppDevTools). Each one use a different combinations of Gradle module and variant.

| Artifact | Module | Variant | Description | Publication |
| --- | --- | --- | --- | --- |
| es.rafaco.inappdevtools | [plugin](https://github.com/rafaco/InAppDevTools/tree/master/plugin) | - | IADT plugin for Gradle| [Gradle Plugin Portal](https://plugins.gradle.org/plugin/es.rafaco.inappdevtools) |
| es.rafaco.inappdevtools:support | [library](https://github.com/rafaco/InAppDevTools/tree/master/library) | support | IADT library for Support libraries | [Bintray](https://bintray.com/rafaco/InAppDevTools/support) / [jCenter](https://jcenter.bintray.com/es/rafaco/inappdevtools/support/) |
| es.rafaco.inappdevtools:androidx | [library](https://github.com/rafaco/InAppDevTools/tree/master/library) | androidx | IADT library for AndroidX libraries | [Bintray](https://bintray.com/rafaco/InAppDevTools/androidx) / [jCenter](https://jcenter.bintray.com/es/rafaco/inappdevtools/androidx/) |
| es.rafaco.inappdevtools:noop | [noop](https://github.com/rafaco/InAppDevTools/tree/master/noop) | - | IADT library, no operational | [Bintray](https://bintray.com/rafaco/InAppDevTools/noop) / [jCenter](https://jcenter.bintray.com/es/rafaco/inappdevtools/noop/) |
| es.rafaco.compat:support | [compat](https://github.com/rafaco/InAppDevTools/tree/master/compat) | support | Compat library for Support libraries | [Bintray](https://bintray.com/rafaco/Compat/support) / [jCenter](https://jcenter.bintray.com/es/rafaco/compat/support/) |
| es.rafaco.compat:androidx | [compat](https://github.com/rafaco/InAppDevTools/tree/master/compat) | androidx | Compat library for AndroidX libraries | [Bintray](https://bintray.com/rafaco/Compat/androidx) / [jCenter](https://jcenter.bintray.com/es/rafaco/compat/androidx/) |
| es.rafaco.iadt.demo | [demo](https://github.com/rafaco/InAppDevTools/tree/master/demo) | androidx/support | Demo app  | ~~[Google Play](https://play.google.com)~~ |
| inappdevtools.org | [website](https://github.com/rafaco/InAppDevTools/tree/master/website) | - | Promo website  | [inappdevtools.org](https:/inappdevtools.org) |


### AndroidX/Support artifacts

Our project have predefined "Run Configurations" for AndroidX or Support builds per each module. Use them to automatically switch between AndroidX or Support builds.

In a nutshell, we use a mix of techniques to generate artifacts for both libraries from the same source code:
- Libraries dependencies are configured per variant
- AndroidX Gradle properties are set by command line
- A Java preprocessor change source imports and other source references per variant (Compat module)

This techniques overrides standard switch on Android Studio via "Build Variants" panel, so it doesn't work in our project. To re-enable it and manually build AndroidX variants of any submodule: remove custom command line args and restore AndroidX properties at gradle.properties file (`android.useAndroidX=true` and `android.enableJetifier=true`).

Sources at our repo should always be ready to build support variant, as it also works on AndroidX project but not the other way around. Test your build switching to Androidx but perform a last build using Support libraries before committing, to restore support sources.

### 'Sync' in Android Studio 4.0 or above

Starting from Android Studio 4.0 (May 2020), "Sync Project with Gradle files" feature will not work when called directly on this project and you will see the following error:
```error
This project uses AndroidX dependencies, but the 'android.useAndroidX' property is not enabled. Set this property to true in the gradle.properties file and retry.
The following AndroidX dependencies are detected: ...
```
You have to use any of our "Run Configurations" and the dependent 'Sync' will work, as they properly setup 'android.useAndroidX' flags before calling 'Sync'.

### Publishing to your local repository

To build all our artifacts and publish them to your local Maven repository, use `Deploy all to local (DEV)` run configuration predefined in our project. Individual run configurations are also available and named like `Publish [MODULE] [VARIANT] to LOCAL`.


### Using your local artifacts

To load locally published artifacts into your app, you have to add local repositories definitions to your project.

On your **root build.gradle** file, add `mavenLocal` repository for `allprojects`:
```gradle
allprojects {
    repositories {
        mavenLocal()
        ...
    }
}
```
For the plugin repository it depends on the way you choose to include it in your project. If you use the modern `plugins` closure, go to your **root settings.gradle** file and add a `pluginManagement` closure defining `mavenLocal` and standard `gradlePluginPortal` repositories (it should be before any other settings):
```gradle
pluginManagement {
    repositories {
        mavenLocal()
        gradlePluginPortal()
    }
}
```
If you use the legacy `classpath` closure, go to your **root build.gradle** file, and add `mavenLocal` to your `buildscipt` `repositories`:
```gradle
buildscript {
    repositories {
        google()
        jcenter()
        mavenLocal()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:X.X.X'
        classpath "es.rafaco.inappdevtools:inappdevtools-plugin:X.X.X"
    }
}
```

## Continuous Integration <a name="ci"/>

We use CircleCi to automatise tests for commit and for PR. We currently perform a build for every artifact and generate some reports. Unit test are not implemented.

1. Build
    1. Assemble and include PLUGIN
    2. Assemble and local publish COMPAT SupportDebug
    3. Assemble and local publish COMPAT AndroidXDebug
    4. Assemble NOOP Debug
    5. Assemble LIBRARY SupportDebug
    6. Assemble DEMO SupportDebug
    7. Assemble LIBRARY AndroidxDebug
    8. Assemble DEMO AndroidxDebug
2. Report:
    1. Lint report LIBRARY SupportDebug
    2. Lint report DEMO SupportDebug
    3. Sonar report ALL SupportDebug and upload to SonarCloud

<table border="0">
<tr><td></td><td>master</td><td>develop</td></tr>
<tr><td>Circle-Ci build</td><td>

[![CircleCI](https://circleci.com/gh/rafaco/InAppDevTools/tree/master.svg?style=svg)](https://circleci.com/gh/rafaco/InAppDevTools/tree/master)  

</td><td>

[![CircleCI](https://circleci.com/gh/rafaco/InAppDevTools/tree/master.svg?style=svg)](https://circleci.com/gh/rafaco/InAppDevTools/tree/develop)  

</td></tr>
<tr><td>Sonar Status</td><td>

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=rafaco_InAppDevTools&metric=alert_status)](https://sonarcloud.io/dashboard?id=rafaco_InAppDevTools)  
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=rafaco_InAppDevTools&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=rafaco_InAppDevTools)  
[![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=rafaco_InAppDevTools&metric=reliability_rating)](https://sonarcloud.io/dashboard?id=rafaco_InAppDevTools)  
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=rafaco_InAppDevTools&metric=security_rating)](https://sonarcloud.io/dashboard?id=rafaco_InAppDevTools)  

</td><td>

//TODO

</td></tr>
<tr><td>Sonar Issues</td><td>

[![Bugs](https://sonarcloud.io/api/project_badges/measure?project=rafaco_InAppDevTools&metric=bugs)](https://sonarcloud.io/dashboard?id=rafaco_InAppDevTools)  
[![Code Smells](https://sonarcloud.io/api/project_badges/measure?project=rafaco_InAppDevTools&metric=code_smells)](https://sonarcloud.io/dashboard?id=rafaco_InAppDevTools)  
[![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=rafaco_InAppDevTools&metric=vulnerabilities)](https://sonarcloud.io/dashboard?id=rafaco_InAppDevTools)  
[![Technical Debt](https://sonarcloud.io/api/project_badges/measure?project=rafaco_InAppDevTools&metric=sqale_index)](https://sonarcloud.io/dashboard?id=rafaco_InAppDevTools)  

</td><td>

//TODO

</td></tr>
<tr><td>Sonar Metrics</td><td>

[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=rafaco_InAppDevTools&metric=coverage)](https://sonarcloud.io/dashboard?id=rafaco_InAppDevTools)  
[![Duplicated Lines (%)](https://sonarcloud.io/api/project_badges/measure?project=rafaco_InAppDevTools&metric=duplicated_lines_density)](https://sonarcloud.io/dashboard?id=rafaco_InAppDevTools)  
[![Lines of Code](https://sonarcloud.io/api/project_badges/measure?project=rafaco_InAppDevTools&metric=ncloc)](https://sonarcloud.io/dashboard?id=rafaco_InAppDevTools)  

</td><td>

//TODO

</td></tr>
</table>

For other branches swap it manually at [Circle-Ci](https://circleci.com/gh/rafaco/InAppDevTools/) or [SonarCloud](https://sonarcloud.io/dashboard?id=rafaco_InAppDevTools)

## Coding standards
//TODO

