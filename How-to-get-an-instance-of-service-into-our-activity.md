### `Initial steps`
* As mentioned in [steps here](https://github.com/devrath/AndroidMediaPlayer/wiki/Where-to-bind-and-where-to-unbind-the-bound-service), We can define a service and connect to a client.
* As of now both clients and services are different entities. 
* These are connected by a `service connection` object, We can assume this is a link.

### `How client communicates to service ?`
* In the `service connection` object, In the `onServiceConnected` method, We get a `Ibinder` param reference.
* We can use this reference to communicate with the service from the clients.
* In the `onBind()` method we have a return type `IBinder` which can be used to connect the service from the client.
* The `IBinder` helps the client and service to communicate.

### `How to use IBinder`
* Now we know that the service provides `Ibinder` to communicate with the client
* `IBinder` is nothing but an interface.
* We cannot create an object of the interface, So we ask a class that implements `IBinder` and then create the object of that class, By doing so we have provided the body for the implementation of the interface methods.
* Now from the document we can see that instead of implementing the `IBinder` class they suggest using the `Binder` class that in turn implements `IBinder` interface.
* _**We need to create a class that extends `Binder` class to send the service to client**_

### `Code`
#### `Client Code`
```kotlin
class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding

    private var isServiceBound = false
    private lateinit var mPlayerService : PlayerService

    /**
     * < ************************** > LifeCycle Methods < **************************>
     */
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        initOnCreate()
    }

    override fun onStart() {
        super.onStart()
        initOnStart()
    }

    override fun onResume() {
        super.onResume()
        initOnResume()
    }

    override fun onStop() {
        super.onStop()
        initOnStop()
    }

    override fun onDestroy() {
        super.onDestroy()
        initOnDestroy()
    }
    /**
     * < ************************** > LifeCycle Methods < **************************>
     */


    /**
     * < ************************** > Init Methods < *****************************>
     */
    private fun initOnCreate() {
        Log.d(APP_TAG, "Activity - onCreate is called")
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)
        setOnClickListeners()
    }

    private fun initOnStart() {
        Log.d(APP_TAG, "Activity - onStart is called")
        bindPlayerService()
    }

    private fun initOnResume() {
        Log.d(APP_TAG, "Activity - onResume is called")
    }

    private fun initOnStop() {
        Log.d(APP_TAG, "Activity - onStop is called")
        if(isServiceBound){
            // We call un-bind only if the service is actually bound
            unBindPlayerService()
            // Set the flag to false
            isServiceBound = false
        }
    }

    private fun initOnDestroy() {
        Log.d(APP_TAG, "Activity - onDestroy is called")
    }
    /**
     * < ************************** > Init Methods < *****************************>
     */

    /**
     * < ************************** > User Defined Methods < **********************>
     */
    private fun setOnClickListeners() {
        binding.apply {
            playAndPauseId.setOnClickListener {

            }
            stopId.setOnClickListener {

            }
        }
    }

    private fun bindPlayerService() {
        val service = Intent(this, PlayerService::class.java)
        bindService(service,serviceConn,Context.BIND_AUTO_CREATE)
    }

    private fun unBindPlayerService(){
        unbindService(serviceConn)
    }
    /**
     * < ************************** > User Defined Methods < **********************>
     */


    private val serviceConn = object : ServiceConnection {

        override fun onServiceConnected(name: ComponentName?, iBinder: IBinder?) {
            Log.d(APP_TAG, "Player Service onServiceConnected")
            isServiceBound = true
            val localBinder = iBinder as PlayerService.LocalBinder
            mPlayerService = localBinder.service
        }

        override fun onServiceDisconnected(name: ComponentName?) {
            Log.d(APP_TAG, "Player Service onServiceDisconnected")
            isServiceBound = false
        }

    }
}
```

#### `Service Code`
```kotlin
class PlayerService : Service() {

    private lateinit var player : MediaPlayer
    private val context : Context by lazy { this }

    private val mBinder : IBinder = LocalBinder()

    /**
     * < ************************** > Service Methods < **************************>
     */

    override fun onCreate() {
        initOnCreate()
    }

    override fun onBind(intent: Intent?): IBinder? {
        return initOnBind()
    }


    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        initOnStartCommand()
        return super.onStartCommand(intent, flags, startId)
    }

    override fun onUnbind(intent: Intent?): Boolean {
        initOnUnBind()
        return super.onUnbind(intent)
    }


    override fun onDestroy() {
        initOnDestroy()
        super.onDestroy()
    }
    /**
     * < ************************** > Service Methods < **************************>
     */



    /**
     * < ************************** > Init Methods < *****************************>
     */

    private fun initOnCreate() {
        Log.d(APP_TAG, "PlayerService - onCreate is called")
        // Initialize the media player
        player = MediaPlayer.create(context,R.raw.demo_music)
    }

    private fun initOnBind(): IBinder? {
        Log.d(APP_TAG, "PlayerService - onBind is called")
        return mBinder
    }

    private fun initOnStartCommand() {
        Log.d(APP_TAG, "PlayerService - onStartCommand is called")
    }

    private fun initOnUnBind() {
        Log.d(APP_TAG, "PlayerService - onUnBind is called")
    }

    private fun initOnDestroy() {
        Log.d(APP_TAG, "PlayerService - onDestroy is called")
        player.release()
    }
    /**
     * < ************************** > Init Methods < *****************************>
     */


    /**
     * < ************************** > Binder class < *****************************>
     */
    inner class LocalBinder : Binder() {
        // We return the instance of this class in onBind method
        val service : PlayerService
            get() = this@PlayerService
    }
    /**
     * < ************************** > Binder class < *****************************>
     */



    /**
     * < ************************** > Client Methods < *****************************>
     */

    fun play(){
        player.start()
    }

    fun pause(){
        player.pause()
    }

    fun stop(){
        if(player.isPlaying){
            player.stop()
        }
    }

    fun togglePlayPause(){
        if(player.isPlaying){ pause() } else{ play() }
    }

    /**
     * < ************************** > Client Methods < *****************************>
     */

}
```

