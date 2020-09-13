The `Form<R>` [middleware](https://github.com/hugglesfox/firestorm/wiki/Middlewares) enables easy parsing of forms. An example usage would be

```cpp
Outcome middlewares() {
  return MiddleWares<UserDefinedRoute>()
      .add(new Form<UserDefinedRoute>())
      .outcome(*this);
}
```

## Form data

All routes which utilize the `Form<R>` middleware must have an attribute named `form_data` defined as

```cpp
FormData form_data;
```

`FormData` is a hashmap containing the names of each form field along with it's value. For an example of one had a form which looked like so

```html
<form action="/" method="post">
  <label for="name">Name: </label>
  <input type="text" id="name" name="name"><br>
  <input type="submit" value="Submit">
</form>
```

the value of the name field could be aquired using 

```cpp
form_data["name"]
```

## Invalid forms

If the `Form<R>` receives body data which does not contain the `Content-Type: application/x-www-form-urlencoded` then the middleware will return `Outcome::Failure` rather then throw an error. This is to allow for one to use multiple routes to parse the posted data if one wanted to allow multiple data types to be submitted to the same API resource.
