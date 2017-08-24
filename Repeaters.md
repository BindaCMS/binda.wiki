## Repeaters

Generally a _field setting_ is associated to a single content entry. Therefore if a _field setting_ has type `text` there will be only one `Binda::Text` related to it.

If you want to have multiple entries for a single _field setting_ you need to create a _repeater_. 

For example: lets say you have a _Movie_ component and you need to list some credits. You can create a _repeater_ and add a field setting with type `string` and name it _credit_. In the _movie_ editor you will able to add as many credit field you like. 

Another example: imagine you setup a repeater with two children, a string and a asset field.
```
page (structure)
|__ default details (field_group)
    |__ slide (repeater)
        |__ title (string)
        |__ image (asset)
```
Then on the component editor you can
```
My first page (component)
|__ slide_1
    |__ 'My first slide'
    |__ img_1.png
|__ slide_2
    |__ 'My second slide'
    |__ img_2.png
|__ slide_3
    |__ 'My last slide'
    |__ img_999.png

```

The code can be something like this:

```Ruby
@page = Binda::Component.find_by('slug', 'my-first-page')

@page.get_repeater('slide').each do |slide|
  slide.title
  slide.get_image_path
end
```

A better way would be to use the `get_repeater` helper. Find specific info in the [technical documentation](http://www.rubydoc.info/gems/binda/Binda%2FDefaultHelpers:get_repeater). 

```Ruby
@slides = get_repeater('slide', { fields: [ 'strings', 'assets' ]})

@slides.each do |slide|
  slide.title
  slide.get_image_path
end
```

To be able to use this helper you need to include the `::Binda::DefaultHelpers` in `app/controller/application_controller.rb`. This should be already there after the installation, but it's good to know in case you accidentaly delete it.

```Ruby
# app/controller/application_controller.rb
class ApplicationController < ActionController::Base
  include ::Binda::DefaultHelpers
end
```

The repeater model `Binda::Repeater` can make use of any of the [field helpers](https://github.com/lacolonia/binda/wiki/Fields#helpers).