`Components` are instances of a `Structure`.

In order to retrieve a `Component` you can use one of the following methods:

```Ruby
@component = Binda:Component.where("slug = 'my-first-component'").first
```

or, if you are using [friendly_id](https://github.com/norman/friendly_id) gem:
```Ruby
@component = Binda:Component.friendly.find('my-first-component')
```