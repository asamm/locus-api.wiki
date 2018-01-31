## Setup of project.

Suggested developing tool: _Android Studio_

- create/use new project for your application. How to create project: [here](https://developer.android.com/studio/projects/create-project.html)

## Adding Locus API

### Using Locus API as dependency

- in most cases, using Locus API available over Maven should be perfect for you. To do it, open build.gradle file of your module (not the root build.gradle) and add dependency to Locus API

```
dependencies {
    // get locus API
    compile 'com.asamm:locus-api-android:[latest]'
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

### Using global parameters
_Locus API Sample_ application (and also add-ons we publish) warn about missing parameters. 

All parameters needed to sign app, place into *gradle.properties* file in `~/.gradle` directory as follows:

```
# Setup signing by DEBUG certificate
SIGN_DEBUG_STORE_FILE = 'path to debug keystore'
SIGN_DEBUG_STORE_PASSWORD = android
SIGN_DEBUG_KEY_ALIAS = androiddebugkey
SIGN_DEBUG_KEY_PASSWORD = android

# Setup signing by RELEASE certificate
SIGN_RELEASE_STORE_FILE = 'path to release keystore'
SIGN_RELEASE_STORE_PASSWORD = password
SIGN_RELEASE_KEY_ALIAS = key_alias
SIGN_RELEASE_KEY_PASSWORD = key_password
```

All parameters needed to work with project, place into *gradle.properties* file in root of project directory as follows:
```
# Base compile parameters
# https://developer.android.com/studio/releases/build-tools.html
PARAM_COMPILE_SDK_VERSION = 26
PARAM_BUILD_TOOLS_VERSION = 27.0.1
PARAM_MIN_SDK_VERSION = 15
PARAM_TARGET_SDK_VERSION = 25

# Libraries
LIB_ANDROID_SUPPORT = 27.0.0
```