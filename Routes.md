Routes are user defined objects which define how to respond to HTTP requests. All routes must be a child of the `Route` class and follow the same basic template

```cpp
class UserDefinedRoute : public Route {
// All methods and attributes which FireStorm needs to use/modify must be public
public:
  // Required for the Router middleware
  UriArgs uri_args;

  Outcome middlewares() {
    return MiddleWares<UserDefinedRoute>()
        .add(new Router<UserDefinedRoute>(HTTP_GET_METHOD, {"/"}))
        .outcome(*this);
  }

  Response response() {
    return plain("Hello World!", HTTP_STATUS_OK);
  }
};
```

The important bits here are the `middlewares()` and `route()` methods.

## Registering middlewares

Middlewares for a route are not only defined in the route but in order to not break the C++ static typing system must also be called by from inside the route hence why middlewares are defined using the a `middlewares()` method. The signature for the method is as follows

```cpp
Outcome middlewares();
```

The `Outcome` varient which is returned is the collective outcome of all the middlewares. This means that if any of the middleware for that route were to fail then `middlewares()` would return an `Outcome::Failure`. The `MiddleWares` object is designed to simplify this process. 

If the `middlewares()` method is not defined then the default is to always return `Outcome::Success`.

## Returning a response

If all the middlewares have returned `Outcome::Success` then the `response()` method is called for that route. The response method's signature is as follows

```cpp
Response response();
```

The returned `Response` will be sent to the client (see [Responses](https://github.com/hugglesfox/firestorm/wiki/Responses) for more information on creating responses)

If the `response()` method is not defined then the default is to return a `500 Internal Server Error`.