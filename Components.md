`Components` are instances of a `Structure`.

In order to retrieve a single `Component` you can use one of the following methods:

## Using the helper

A useful helper is `get_components`. This helper will retrieve all _components_ from a specific _structure_. Find specific info in the [technical documentation](http://www.rubydoc.info/gems/binda/Binda%2FDefaultHelpers:get_components). 

To be able to use this helper you need to include the `::Binda::DefaultHelpers` in `app/controller/application_controller.rb`. This should be already there after the installation, but it's good to know in case you accidentaly delete it.

```Ruby
# app/controller/application_controller.rb
class ApplicationController < ActionController::Base
  include ::Binda::DefaultHelpers
end
```

Then in any of your controllers you can retrive the components belonging to a specific structure just using the structure slug. Let's see an example that uses the `page` structure to retrieve all related components.

```Ruby
get_components('page')
# return all published pages sorted by position

get_components('page', { published: false })
# return all published and draft pages sorted by position

get_components('page', { custom_order: 'created_at DESC' })
# return all published pages sorted chronologically

get_components('page', { fields: ['strings'] })
get_components('page', { fields: ['strings', 'dates', 'assets'] })
# it optimizes the query in order to avoid the N+1 issue 
# useful if you are going to request any field from these components
# or from any repeaters

get_components('page', { published: true, custom_order: 'name', fields: ['string', 'repeaters'] })
# it's then possible to create any sort of combination
```

To retrieve a single _component_ you can use `get_component`. As the above one, this is included in `::Binda::DefaultHelpers`. Is as easy as the above one, find specific info in the [technical documentation](http://www.rubydoc.info/gems/binda/Binda%2FDefaultHelpers:get_component)


## Using the rails way

Retrieve a single component

```Ruby
@component = Binda::Component.find_by( slug: 'my-first-component')
```

Retrieve a single component but eager load the field setting needed. This optimize the query and greatly reduce request time.

```Ruby
@component = Binda::Component.find_by( slug: 'my-first-component').includes( ['strings', 'texts', 'assets', 'selections'] )
```

Then, if you want to retrieve all components that belongs to a specific structure **don't** do the following:

```Ruby
# VERY SLOW!
@structure = Binda::Structure.find_by( slug: 'my-structure')
@components = @structure.components
```

**Do this instead!**

```Ruby
# FASTER!
@components = Binda::Component.where( structure_id: Binda::Structure.where( slug: 'my-structure' ).pluck( :id ) )
```

You can add any other option to the query then:

```Ruby
@components = Binda::Component.where( structure_id: Binda::Structure.where( slug: 'my-structure' ).pluck( :id ) ).published.order('name').includes( ['strings', 'texts', 'assets', 'selections'] )
```