# `Bind/Unbind the service in the activity`

`Good Approach`
* We can bind in the `onCreate()` and unbind in the `onDestroy()`
* We can also bind in `onStart()` and unbind in the `onStop()` 

`Not recommended Approach`
* Binding in `onResume()` and unbinding in `onPause()`
