In case, you know tracks ID identificator, there are methods what to do with this track.
## How to obtain `trackId`
* [Own function in Track screen](https://github.com/asamm/locus-api/wiki/Own-function-in-Track-screen)

## Work with `trackId`

### Get track object
* _Locus Map 3.9+_
* method is done in SYNC over ContentProvider
* no need to have running target app

```
val track: Track? = ActionBasics.getTrack(context, locusVersion, trackId)
```

### Get track in the specific file format
* _Locus Map 3.37+_
* method is done over exchange of intents between activities
* to handle exported file, no permission is needed. The exported file is provided over FileProvider API.

**1.** From your activity, request exported track
```
ActionBasics.getTrackInFormat(activity, REQUEST_CODE_GET_TRACK_AS_GPX, locusVersion, 
        trackId, ActionBasics.FileFormat.GPX)
```

**2.** Handle received result in your activity
```
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
    if (requestCode == RC_GET_TRACK_IN_FORMAT) {
        if (resultCode == Activity.RESULT_OK && data != null && data.data != null) {
            try {
                val targetFile = createTempFile(System.currentTimeMillis().toString(), "gpx")
                // copy data from inputStream to own file in temp directory
                copy(contentResolver.openInputStream(data.data!!), targetFile)

                // well ... we have now own file with exported track
            } catch (e: Exception) {
                Logger.logE(TAG, "onActivityResult($requestCode, $resultCode, $data)", e)
            }
        } else {
            // most probably canceled
        }
    }
}
```