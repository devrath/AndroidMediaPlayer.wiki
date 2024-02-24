### `Why a separate process`
* Say you have minimized the app and the service is running, It is possible that sometime in the future, the Android OS will remove the activity because of the need for memory.
* When the activity is removed, The process associated with the activity also is removed. 
* Thus the service and threads attached to the process are also removed.
* So we can make the service run in a different process and by doing so, Even if the activity is destroyed and the service that is involved in the different process is not destroyed.

### `How Android picks which process to kill`
_**Android has a method that determines which process to kill first and which to kill last.**_

`1` **Foreground Processes**
  * These are the processes that are lastly to be killed 
  * This is a type of process that the user is currently interacting with.
  * When we are interacting with the app by clicking buttons, We consider this app process to be the foreground process.

`2`.  

`3`.  

`4`.  

`5`.  </br>

