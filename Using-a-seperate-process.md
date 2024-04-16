## `Add the process tag in the manifest`
* We mark the service to be run in a `separate process` as below 

```xml
<service android:name=".service.PlayerService"
         android:process=":playerprocess"/>
```