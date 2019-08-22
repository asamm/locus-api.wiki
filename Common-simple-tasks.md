**Last update: API 0.9.0**

### Get active Locus Map version

To call most of API functions, `LocusVersion` object is needed. To obtain current Locus Map version, use

```kotlin
val lv = LocusUtils.getActiveVersion(ctx)
```

or to iterate over all available app versions (imagine Locus Map Free & Pro on the same device), use

```kotlin
val versions = LocusUtils.getAvailableVersions(context)
```

### Get app core information

Object [`LocusInfo`](locus-api-android/src/main/java/locus/api/android/objects/LocusInfo.kt) hold all core information about certain Locus Map application.

```kotlin
val locusInfo = ActionBasics.getLocusInfo(ctx, lv)
```

With known `LocusInfo`, you may get answers on

#### Is Locus running?

```
locusInfo.isRunning()
```

#### Where is the Locus Map root directory

```kotlin
locusInfo.getRootDirectory()
```

And so on. Check Javadocs for LocusInfo object to see all available options.

### Fast work with certain version after received intent

Since Locus version 279, all intents that Locus send contains it's `packageName`, so you may use

```kotlin
val lv = LocusUtils.createLocusVersion(ctx, intent)
```

to immediately construct required `LocusVersion` from received intent.