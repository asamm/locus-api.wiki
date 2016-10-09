Function called Periodic updates is one of most powerful tools of Locus API. Shortest description may sound like "What is happen in Locus Map now?". Periodic updates allows you to react on activity (move of map, stats of track recording, navgation, etc.) in Locus Map application and offer some interesting response back to user (values on watches, points/tracks in around, etc.).

## How to start

Nice sample how periodic updates works is in [Dashboard sample](https://github.com/asamm/locus-api/blob/master/locus-api-android-sample/src/main/java/com/asamm/locus/api/sample/ActivityDashboard.java).

### 1. prepare `UpdateHandler`
`PeriodicUpdatesHandler` is a class that will handle received intents from Locus application and prepare necessary object for further processing without need to worry about content of intents.

```
private PeriodicUpdatesHandler.OnUpdate updateHandler =
        new PeriodicUpdatesHandler.OnUpdate() {

            @Override
            public void onUpdate(LocusVersion locusVersion, UpdateContainer update) {
                // we have valid container, let's perform some tasks now
            }

            @Override
            public void onIncorrectData() {}
};
```

### 2. prepare `BroadcastReceiver`
Periodic updates are based on receiving intents over [BroadcastReceiver](https://developer.android.com/reference/android/content/BroadcastReceiver.html), so we need to initialize receiver for this at first.

```
BroadcastReceiver receiver = new BroadcastReceiver() {

    @Override
    public void onReceive(Context context, Intent intent) {
        if (isFinishing()) {
            return;
        }

        // handle received data
        PeriodicUpdatesHandler.getInstance().onReceive(
                ActivityDashboard.this,
                intent, updateHandler);
    }
};
```

### 3. Register `BroadcastReceiver`

We have prepared received, just register it in your context.

```
IntentFilter filter = new IntentFilter(LocusConst.ACTION_PERIODIC_UPDATE);
context.registerReceiver(receiver, filter);
```

### 4. Unregister `BroadcastReceiver`

When you are done, do not forget to unregister your receiver

```
context.unregisterReceiver(receiver);
```

## FAQ

### No updates are received

To receive PeriodicUpdates it is necessary that

1. Locus is running - [check it](https://github.com/asamm/locus-api/wiki/Common-simple-tasks#is-locus-running)
2. Periodic updates are enabled - with [known LocusInfo](https://github.com/asamm/locus-api/wiki/First-steps#locusinfo) object, simply use `locusInfo.isPeriodicUpdatesEnabled()`

### Start application automatically with start of Locus?

Sure, it is possible. You may define your BroadcastReceiver as class registered in your `manifest.xml` file, like this

```
<receiver 
    android:name=".receivers.PeriodicUpdateReceiver">

    <intent-filter>
        <action 
            android:name="locus.api.android.ACTION_PERIODIC_UPDATE"/>
    </intent-filter>
</receiver>
```
With this statically define receiver, everytime Locus application starts broadcasting events, your receiver will be notified about it.

### Enable/disable static receiver

You may also use combination of statically defined receiver (in `manifest.xml` file) that is disabled by default and enabled only when needed. This is very useful method that may be used for cases when you wants to let user decide if he wants to react with your application on broadcasts.

For this, you may use `ActionTools.enablePeriodicUpdatesReceiver()` and `ActionTools.disablePeriodicUpdatesReceiver()` functions of Locus API.
