## Setup of project.

Suggested developing tool: _Android Studio_

- create/use new project for your application. How to create project: [here](https://developer.android.com/studio/projects/create-project.html)

## Adding Locus API

### Using Locus API as the dependency

- in most cases, using Locus API available over Maven should be perfect for you. To do it, open build.gradle file of your module (not the root build.gradle) and add dependency to Locus API. Do not forget also dependency on Kotlin runtime.

```
dependencies {
    // Kotlin
    implementation 'org.jetbrains.kotlin:kotlin-stdlib-jdk8:' + KOTLIN_VERSION

    // get locus API
    implementation 'com.asamm:locus-api-android:[latest]'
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

- add dependency as in the first case, but now directly on downloaded _Locus API_ module
```
dependencies {
    // use locus API
    implementation project(':core:locus-api-android')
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

All parameters needed to work with project, place into *gradle.properties* file in the root of project directory as we did for our [main gradle.properties](https://github.com/asamm/locus-api/blob/master/gradle.properties) file.