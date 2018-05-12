## Basic information

[Android Broadcasts](https://developer.android.com/guide/components/broadcasts) is a mechanism through which applications in Android communicate. One application may send to second (or also internally between own components) piece of information bundled in [Intent] object. Mechanism how data are send is called broadcasting.

## How to

Locus Map since version 3.31 supports new bunch of commands, that are received as Broadcast intent with defined tasks & actions to do. 

Every send broadcast has to have defined `tasks` parameter with well formatted JSON object. Tasks usually has another parameters. In most cases, it is `action` parameter that defined sub-action. More in definition below.

Every single task may have defined only single `action` parameter with aditional extra parameters. List below display all available `tasks` and it's possible `actions`.

## Tasks

### `map_center`
* `action: "on"`
  * enable map centering
* `action: "off"`
  * disable map centering
* `action: "toggle"`
  * toggle map centering

### `map_move_x`
* `value: [+,-]X`
  * move map in X-axis direction (`+` => right), by defined `X` value
* `unit: "[%,dp,px]"` (optional)
  * optional units, that may modify `value`

### `map_move_y`
* `value: [+,-]X`
  * move map in Y-axis direction (`+` => bottom), by defined `X` value
* `unit: "[%,dp,px]"` (optional)
  * optional units, that may modify `value`

### `map_zoom`
* `action: "+"`
  * perform zoom-in action
* `action: "-"`
  * perform zoom-out action
* `action: "value"`
  * `value: [1-26]`
    * zoom to certain value

### `open`
* `action: "menu"`
  * open app main menu

### `screen_on_off`
* `action: "on"`
  * turn screen on
* or `action: "off"`
  * turn screen off
* or `action: "toggle"`
  * toggle screen on/off state

### `track_record`
* `action: "start"`
  * `name: "My profile"` (optional)
    * start track recording, optionally with certain profile defined by `name`
* `action: "stop"`
  * `auto_save: [true,false]` (optional)
    * stop track recording, optionally with automatic save of track
* `action: "pause"`
    * pause active track recording
* `action: "toggle"`
    * only work if recording is started. If recording is `running`, pause it, otherwise if is `paused`, un-pause it
* `action: "add_wpt"`
  * `name: "Point name"` (optional)
  * `auto_save: [true,false]` (optional)
  * `action_after: "[audio,photo,video]"` (optional)
    * add waypoint to current active recording. Extra parameters are optional and may predefine point `name`, allow to save point automatically and also allows to take a audio/photo/video point directly.

## Samples

Samples below show parameters that needs to be defined for custom `intents` or for example for **Tasker** application. All intents needs to be send as `broadcasts` (in **Tasker** defined as `Broadcast Receiver`).

### Zoom in map

_action_: `com.asamm.locus.ACTION_TASK`

_extra_: `tasks: { map_zoom: { action: "+" } }`

### Move with map
to right and bottom by 25% of screen

_action_: `com.asamm.locus.ACTION_TASK`

_extra_: `tasks: { map_move_x: { value: 25, unit: "%" }, map_move_y: { value: 25, unit: "%" } }`

### Start track recording

_action_: `com.asamm.locus.ACTION_TASK`

_extra_: `tasks: { track_record: { action: "start", name: "Hiking" } }`