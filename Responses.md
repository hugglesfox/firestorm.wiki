Responses are defined using the `Response` type but one should always opt to use the provided helper functions listed below when possible.

```cpp
struct Response {
  http_status_code status;
  vector<string> headers;
  string content_type;
  string body;
};
```

## Creating a response

### Status code

Creates a response from a SplashKit [HTTP status code](https://www.splashkit.io/api/types/#http-status-code).

```cpp
Response status(http_status_code status);
```

### Plain text

Creates a plain text response. 

```cpp
Response plain(string text, http_status_code status);
```

### JSON

Creates a JSON response from a SplashKit [`json` type](https://www.splashkit.io/api/json/#json).

```cpp
Response json_data(json data, http_status_code status);
```

## Redirects

The `303 See Other` redirects can be created using the `redirect()` function.

```cpp
Response redirect(string location);

// Example
redirect("/login");  // Creates a redirect to /login
```

## Creating cookies

Cookies can be created by passing a `Cookie` to the `add_cookie()` method of a `Response`. For an example

```cpp
// Create a cookie named user
Cookie c = Cookie("user", "admin");

// Send the cookie it to the client, the response type is irrelevent 
plain("User created", HTTP_STATUS_CREATED).add_cookie(c);
```

## Throwing errors

If a HTTP 4xx or 5xx status code is thrown any stage during a middleware or route, the corresponding error page will be immediately returned to the client. For an example

```cpp
throw HTTP_STATUS_UNAUTHORIZED;
```

will result the unauthorized error handler being used to handle that request.
