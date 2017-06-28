`Components` are instances of a `Structure`.

In order to retrieve a `Component` you can use one of the following methods:

```Ruby
@component = Binda:Component.where( slug: 'my-first-component').first
```

or, if you are using [friendly_id](https://github.com/norman/friendly_id) gem:
```Ruby
@component = Binda:Component.friendly.find('my-first-component')
```

Though a better way is to access the components from the structure parent like so:

```Ruby
@structure = Binda::Structure.where( slug: 'my-structure').first
@component = @structure.components.find{ |c| c.slug == "my-first-component" }
```

## Helpers
A useful helper is `get_components`. This helper will retrieve all _components_ from a specific _structure_. 

To get just published ordered by ID.
```Ruby
get_components('nice-components')
```
To get draft and published
```Ruby
get_components('other-components', false )
```
To get published components but ordered by 'position' column
```Ruby
get_components('other-components', true, 'position ASC' )
```