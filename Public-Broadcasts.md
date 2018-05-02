## Basic information

[Android Broadcasts](https://developer.android.com/guide/components/broadcasts) is a mechanism through which applications in Android communicate. One application may send to second (or also internally between own components) piece of information bundled in [Intent] object. Mechanism how data are send is called broadcasting.

## How to

Locus Map since version 3.31 supports new bunch of commands, that are received as Broadcast intent with defined tasks & actions to do. 
Every send broadcast have to have defined `task` parameter from the list below. Tasks usually has another parameters. In most cases, it is `action` parameter that defined sub-task. In some cases, when more complex information are necessary, `extra` parameter formatted as JSON object may be used.

## Tasks

### `task:map_center`
* `action:on`
  * enable map centering
* or `action:off`
  * disable map centering
* or `action:toggle`
  * toggle map centering

### `map_move_x`
* `extra: {
  value: [+,-]100,
  unit: "[%,dp,px]"
}`
  * move map in X direction (`+` => right)

### `map_move_y`
* `extra: {
  value: [+,-]100,
  unit: "[%,dp,px]"
}`
  * move map in Y direction (`+` => bottom)

### `map_zoom`
* `action:+`
  * perform zoom-in action
* or `action:-`
  * perform zoom-out action
* or `extra: { value: [1-26] }`
  * zoom to certain value

### `open`
* `action:menu`
  * open app main menu

### `screen_on_off`
* `action:on`
  * turn screen on
* or `action:off`
  * turn screen off
* or `action:toggle`
  * toggle screen on/off state

### `track_record`
* `action:start`
  * optional `extra: { name: "My profile" }`
    * start track recording, optionally with certain profile
* or `action:stop`
  * optional `extra: { auto_save: [true,false] }`
    * stop track recording, optionally with automatic save of track
* or `action:pause`
    * pause active track recording
* or `action:add_wpt`
  * optional `extra: { name: "Point name", auto_save: [true,false], action_after: "[audio,photo,video]" }`
    * add waypoint to current active recording. Extra parameters are optional and may predefine point `name`, allow to save point automatically and also allows to take a audio/photo/video point directly.

