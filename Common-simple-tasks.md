### Check all available Locus applications

In case, you wants to offer work with some special Locus version or just to prevent some problems, you may check all available Locus API compatible applications in users devices

```
List<LocusUtils.LocusVersion> apps = LocusUtils.getAvailableVersions(context);
```
### Is Locus running?

With known [`LocusInfo`](https://github.com/asamm/locus-api/wiki/Basic-tasks/_edit#locusinfo) object, you may simply get information if Locus instance is running by

```
locusInfo.isRunning()
```

### Where is Locus root directory

With known [`LocusInfo`](https://github.com/asamm/locus-api/wiki/Basic-tasks/_edit#locusinfo) object, you may simply get information about defined root directory by

```
locusInfo.getRootDirectory()
```

### Fast work with certain version after received intent

Since Locus version 279, all intents that Locus send contains it's `packageName`, so you may use
```
LocusUtils.LocusVersion lv = LocusUtils.createLocusVersion(context, intent);
```
to immediately construct required `LocusVersion` from received intent.