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


