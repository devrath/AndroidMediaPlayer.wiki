### `Why a separate process`
* Say you have minimized the app and the service is running, It is possible that sometime in the future, the Android OS will remove the activity because of the need for memory.
* When the activity is removed, The process associated with the activity also is removed. 
* Thus the service and threads attached to the process are also removed.
* So we can make the service run in a different process and by doing so, Even if the activity is destroyed and the service that is involved in the different process is not destroyed.

### `How Android picks which process to kill`
* _**Android has a method that determines which process to kill first and which to kill last.**_
* _**First no is the last to be killed and 5th is the first to be killed by the OS**_


`1` _**Foreground Processes**_
  * These are the processes that are last to be killed. 
  * This is a type of process that the user is currently interacting with.
  * When we are interacting with the app by clicking buttons, We consider this app process to be the foreground process.

`2` _**Visible Processes**_
  * These are the processes that do not have the foreground components but still affect the user.
  * Activity in the pause state would be running in a visible process.

`3` _**Service Processes**_
  * This is for process running started processes.

`4` _**Background Processes**_
  * If our activity is not visible, Then our process is a background process.

`5`_**Empty Processes**_
  * An empty process is what is left after all the components of the app are destroyed.
  * It's just used for caching.

