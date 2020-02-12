**Last update: API 0.9.0**

Check the [first steps](https://github.com/asamm/locus-api/wiki/First-steps) to get a basic overview of common patterns in Locus API.

## Get app core information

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

## Get app statistics

Object [`UpdateContainer`](https://github.com/asamm/locus-api/blob/master/locus-api-android/src/main/java/locus/api/android/features/periodicUpdates/UpdateContainer.kt) hold a lot of various information about the current map view, location, navigation system etc.

```kotlin
val uc = ActionBasics.getUpdateContainer(ctx, lv)
```

The container is re-generated once per 1/2 second, so more frequent requests result in the same object.

## Fast work with certain version after received intent

Since Locus version 279, all intents that Locus send contains it's `packageName`, so you may use

```kotlin
val lv = LocusUtils.createLocusVersion(ctx, intent)
```

to immediately construct required `LocusVersion` from received intent.

## Start Locus Map if not running

```kotlin
LocusUtils.callStartLocusMap(ctx)
```