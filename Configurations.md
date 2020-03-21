| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `email` | String | null | Default email to use for reports |
| `notes` | String | null | Compilation notes to show on initial dialog |
| `enabled` | boolean | true | Disable all and simulate the no-op library and plugin |
| `enabledOnRelease` | boolean | false | Force enabling our library for release builds of your app. Warning, read [Exposed sources disclaimer](#exposed_sources) |
| `debug` | boolean | false | Enable debug mode for the library. It print extra logs and include our sources to your compilation  |
| `sourceInclusion` | boolean | true | Disable including this module sources in your apk. Read [Exposed sources disclaimer](#exposed_sources) |
| `sourceInspection` | boolean | true | Disable source features and source inclusion. Read [Exposed sources disclaimer](#exposed_sources) |
| `overlayEnabled` | boolean | true | Disable our overlay interface  |
| `invocationByShake` | boolean | true | Disable opening our UI on device shake |
| `invocationByIcon` | boolean | true | Enable a permanent overlay icon to open our UI |
| `invocationByNotification` | boolean | false | Show a permanent notification to open the UI. Warning: it currently use a foreground service so your app will not be killed on background |
| `callDefaultCrashHandler` | boolean | false | Propagate unhandled exceptions to the default handler (for Crashlytics and similar) |
| `injectEventsOnLogcat` | boolean | false | Inject IadtEvents on logcat to see them on the standard Logcat output. |

>TODO: Document which ones affect our plugin also

## 1. Enabled
This is our main on/off switch. Setting `enabled = false` will disable our plugin and our library in your compilations.

>TODO: Show how to redefine it per variant

## 2. Enabled on release
You can disable our release protection mechanisms and enable our library in your release builds, which can be useful for beta versions or internal distributions using release builds. To do so, include `enabledOnRelease = true` in your configuration.

Remember that you also need to stop using our `noop` artifact in your release dependencies. Replace it by any of our operational ones: `androidx` or `support`.

## 3. Source inclusion and Source Inspection

When this library is enabled, **your source code get exposed to anyone who get your APK**. It can be navigate and visualize throw our UI and someone could also extract them un-compiled from your APK file.

If you don't want to show all or some of your proprietary sources in your internal builds, you have few options:

* ~~(TODO) Exclude concrete source files by configuration. Useful for specific files with sensible information like passwords, api keys,...~~
* Disable source inclusion by configuration, using `sourceInclusion = false`. Your apk will not include your sources but assets inspection will be available in our overlay.
* Disable source inspection by configuration, using `sourceInspection = false`. Your apk will not include your sources and our interface will not show your assets.
<!--* ~~(TODO) Enable tester mode~~-->
* Disable our library by configuration, using `enabled = false`. Your apk will not include your sources and all our features will be disabled but in your apk.
* Disable our library by using the `noop` dependency. No source included, all disabled and with minimal apk size increase.

Disabling source inclusion or source inspection you also lost the following features: browse sources, view source, share source and stacktrace navigation throw your source lines.

