## Request headers

The headers of a request can be acquired using the `headers()` function. The `headers()` signature is as follows

```cpp
Headers headers(http_request request);
```

where `Headers` is a hashmap of the headers and `request` is a request.

## Request cookies

The cookies of a request can be acquired using the `cookies()` function. The `cookies()` signature is as follows

```cpp
Cookies cookies(http_request request);
```

where `Cookies` is a hashmap of the cookies and `request` is a request.

**Note:** The `Cookies` type has no coloration with the [`Cookie` type](https://github.com/hugglesfox/firestorm/wiki/Responses#creating-cookies) used for specifying cookies to be sent to the client. This is due to the extra parameters required when creating cookies. 