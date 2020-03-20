
##### Table of Contents

- [Demo](#sample)
- [Installation](#setup)
  - [Limitations](#req)
  - [Basic setup](#basic)
  - [Exclude modules](#modules)
  - [Add network interceptor](#network)
- [Usage](#usage)
  - [Invocation](#invocation)
  - [Configuration](#configuration)
- [Features](#features)
  - [Overlay system](#overlay)  
  - [Friendly logger](#friendly)
  - [Crash handler](#crash)
  - [Inspectors](#inspector)
  - [Reports](#reports)
- [Customization](#customization) 


## Demo App <a name="sample"/>
A demostration app is available to download from GooglePlay (comming soon). It's allow you to play staight away with our library installed on an app.

His source code is in this repository ("sample" folder) and it's contains implementation examples. Clone the project and run the sample app module to install it into a real device or an emulator.

## For PLUGIN DOCUMENTATION
In order to provide this features, your apk contains your source code as well as you compiled code (a zip file asset). 
We can directly read your app's assets but we also include a a zip file in your apk with other source files:
* Your Java source sets. Content of src/main/java plus dynamic inclusions.
* Your resources: Content of src/main/res but excluding the raw folder.
* Build time generated sources. Content of build/generated/ excluding assets and png. 