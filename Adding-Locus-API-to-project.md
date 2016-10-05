## Setup of project.

Suggested developing tool: _Android Studio_

- create/use new project for your application. How to create project: [here](https://developer.android.com/studio/projects/create-project.html)

## Adding Locus API

### Using Locus API as dependency

- in most cases, using Locus API available over Maven should be perfect for you. To do it, open build.gradle file of your module and add dependency to Locus API

```
dependencies {
    // get locus API
    compile 'com.asamm:locus-api-android:0.2.6'
}
```

### Using Locus API source directly

In this case
- checkout source `https://github.com/asamm/locus-api.git` into your working directory
- add modules into your project in `settings.gradle`
```
include ':core:locus-api'
include ':core:locus-api-android'
include ':core:locus-api-android-sample'
```

- add dependency as in first case, but now directly on downloaded _Locus API_ module
```
dependencies {
    // use locus API
    compile project(':core:locus-api-android')
}
```

#### Using global parameters
_Locus API Sample_ application may warn about missing parameters. We use method when all necessary and common parameters are defined in **root**! `build.gradle` file as follows:

```
// define global parameters
ext {
    compileSdkVersion = 23
    buildToolsVersion = '23.0.1'

    // define default parameters
    minSdkVersion = 15
    targetSdkVersion = 23

    // signing of release version
    signDebugPath = 'absolute path to debug keystore'
    signDebugPassword = 'android'
    signDebugKeyAlias = 'androiddebugkey'
    signDebugKeyPassword = 'android'

    signReleasePath = 'absolute path to release keystore'
    signReleasePassword = 'password'
    signReleaseKeyAlias = 'key alias'
    signReleaseKeyPassword = 'key password'
}
```