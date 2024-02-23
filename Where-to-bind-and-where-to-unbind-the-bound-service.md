# `Bind/Unbind the service in the activity`

`Good Approach`
* We can bind in the `onCreate()` and unbind in the `onDestroy()`
* We can also bind in `onStart()` and unbind in the `onStop()` 

`Not recommended Approach`
* Binding in `onResume()` and unbinding in `onPause()`

# How service connection plays the role of Bind/Unbind scenarios
![Untitled Diagram drawio](https://github.com/devrath/AndroidMediaPlayer/assets/1456191/8e69b114-c79e-4246-96e4-307d4530b696)

* The service connection lets us know when the service is connected and when the service is disconnected between the client and the defined service that the client is bound to. 