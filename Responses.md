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

There are multiple functions to automate response creation.

### Status code

Creates a response from a SplashKit [HTTP status code](https://www.splashkit.io/api/types/#http-status-code).

```cpp
Response status(http_status_code status);
```

### Plain text

Creates a plain text response. 

```cpp
Response plain(string text, http_status_code status = HTTP_STATUS_OK);
```

### JSON

Creates a JSON response from a SplashKit [`json` type](https://www.splashkit.io/api/json/#json).

```cpp
Response json_data(json data, http_status_code status = HTTP_STATUS_OK);
```

### HTML

Basic HTML templating is available using the `html()` function. 

```cpp
Response html(string filename, HtmlVars vars, http_status_code status = HTTP_STATUS_OK);
```

HTML template variables take the form of an identifier wrapped in curly braces and are replaced by the value which has the same name as the template variable in the `vars` hashmap. For an example

```html
<h1>Hello {name}</h1>
```
```cpp
return html("hello.html", {{"name", "Hayley"}});
```
would become

```html
<h1>Hello Hayley</h1>
```

If a HTML template does not have a matching key in the `vars` hashmap then it will be ignored.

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
