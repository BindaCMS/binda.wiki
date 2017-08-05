`Components` are instances of a `Structure`.

In order to retrieve a single `Component` you can use one of the following methods:

### Using the helper

A useful helper is `get_components`. This helper will retrieve all _components_ from a specific _structure_. In order to use this helper your application must inherit the method from Binda. To be able to use this helper you need to include the `::Binda::ComponentControllerHelper` in `app/controller/application_controller.rb`.

```Ruby
# app/controller/application_controller.rb
class ApplicationController < ActionController::Base
  include ::Binda::ComponentControllerHelper
end
```

Then in any of your controllers you can retrive the components belongin to a specific structure just using the structure slug. Let's see an example that uses the `page` structure to retrieve all related components.

1) Default option: get the published components ordered by ID.
```Ruby
get_components('page')
```
2) Get draft and published
```Ruby
get_components('page', false )
```
3) Get published components but ordered by 'position' column
```Ruby
get_components('page', true, 'position ASC' )
```

### Using the rails way

```Ruby
@component = Binda::Component.where( slug: 'my-first-component').first
```

or, if you are using [friendly_id](https://github.com/norman/friendly_id) gem:
```Ruby
@component = Binda::Component.friendly.find('my-first-component')
```

### Get components from structure

Then, if you want to retrieve all components that belongs to a specific structure you can do the following:

```Ruby
@structure = Binda::Structure.where( slug: 'my-structure').first
@components = @structure.components
```