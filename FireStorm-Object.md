The `FireStorm` object is the core logic to the framework. It registers your [routes](https://github.com/hugglesfox/firestorm/wiki/Routes) and error pages as well as runs the web server. For an example

```cpp
int main() {
  FireStorm()
    .add_route(new UserDefinedRoute())
    .add_route(new AnotherUserDefinedRoute())
    .ignite(5000);
  return 0;
}
```

## Registering routes

Routes can be registered using the `add_route()` method (see above for an example). The order in which the routes are added is preserved meaning that they will be executed in the same order when the server receives a request.

## Running the web server

The `ignite()` method can be used to start the web server. The `ignite()` method has the following signature

```cpp
void ignite(unsigned int port);
```

where `port` is the TCP port to listen for requests on (we recommend using 5000).