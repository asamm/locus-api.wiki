## LocusVersion - is Locus installed?

Before you start work with Locus Map application, first necessary step is to get information about installed Locus app(s).

Object that transport these data, is called `LocusUtils.LocusVersion`. To get valid `LocusVersion` object, use

```
LocusUtils.LocusVersion activeLocus = LocusUtils.getActiveVersion(context);
if (activeLocus == null) {
    // no Locus application is installed
} else {
    // valid application, let's continue
}
```
`LocusUtils.getActiveVersion()` tries to find all installed Locus Map applications (usually only single one) and compare their parameters. Version you should get in response will be the last active/running. Because this feature do some deeper tests and communicate with Locus Map, use this methods as less as possible. Recommended is only at start of your application.

`LocusUtils.LocusVersion` is core object that will be used in most of API features, so keep it easily available.

## LocusInfo - get basic information

In many situations (state of Locus, working with file system, formatting values for user, some tasks around geocaching, etc.), may be useful to get move information about active Locus version.

For this exists object [LocusInfo](https://github.com/asamm/locus-api/blob/master/locus-api-android/src/main/java/locus/api/android/utils/LocusInfo.java) that contains many interesting facts from Locus life. To get `LocusInfo` for certain LocusVersion, use

```
try {
    LocusInfo info = ActionTools.getLocusInfo(context, activeLocus);
    if (info == null) {
        // for unknown reason (visible in log), info was not loaded
    } else {
        // valid info received
    }
} catch (RequiredVersionMissingException e) {
    e.printStackTrace();
    return false;
}
```

Three cases may happen with this function:
* all is well and valid (non-null) `LocusInfo` object is received
* `null` object is received in case of unexpected error in communication with active Locus version
* `RequiredVersionMissingException` exception is thrown in case, Locus is installed, but is too old to handle this call

What information may be received with `LocusInfo` object? Best to check current [source file](https://github.com/asamm/locus-api/blob/master/locus-api-android/src/main/java/locus/api/android/utils/LocusInfo.java).

## Special tools

### Check all available Locus applications

In case, you wants to offer work with some special Locus version or just to prevent some problems, you may check all available Locus API compatible applications in users devices

```
List<LocusUtils.LocusVersion> apps = LocusUtils.getAvailableVersions(context);
```

### Fast work with certain version after receiving intent

Since Locus version 279, all intents that Locus send contains it's `packageName`, so you may use
```
LocusUtils.LocusVersion lv = LocusUtils.createLocusVersion(context, intent);
```
to immediately construct required `LocusVersion` from received intent.