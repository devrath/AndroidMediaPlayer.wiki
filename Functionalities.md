<div align="center">
  
| **`𝙲𝚘𝚗𝚝𝚎𝚗𝚝𝚜`** |
| ---------- |
| [`Function-1` --> `Enabling simple communication with server and client`](https://github.com/devrath/AndroidMediaPlayer/wiki/Functionalities#function-1----enabling-simple-communication-with-server-and-client) |
| [`Function-2` --> `Keeping service running when the client is not in the foreground`](https://github.com/devrath/AndroidMediaPlayer/wiki/Functionalities#function-2----keeping-service-running-when-the-client-is-not-in-the-foreground) |
| [`Function-3` --> `Running the service in a separate process`](https://github.com/devrath/AndroidMediaPlayer/wiki/Functionalities#function-2----running-the-service-in-a-separate-process) |

</div>

### `Function-1` --> `Enabling simple communication with server and client`
* `Branch` -> `step_1_connecting_client_and_server`
* `Observation`
   * Service is playing when clicked play
* `Drawback`
   * When you minimize the app the service is stopped because `Unbind` is called. We should be able to play the service even though we minimize the app. 
  
### `Function-2` --> `Keeping service running when the client is not in the foreground`
* `Branch` -> `step_2_started_plus_bound`
* `Observation`
   * In the `function-1` we note that when we minimize the app, The `unbind` is called so the service is destroyed, And the player stops playing
   * So the client is destroyed so is the service
   * As a result we need a way to keep the service `bound + started` state so that even if the unbind is called, The service is still in the started state.
   * So when we open the client again, The client must be able to bind to the same service again and we can control the service.
   * We can achieve this by starting our service and not stopping service until the player is completely done playing. 
* `Drawback`
   * When you minimize the app service and kill the app the service is stopped, We should be able to play the service even if the app is killed once the service is started

### `Function-3` --> `Running the service in a separate process`
* `Branch` -> `step_3_using_seperate_process`
