Every field setting is based on a field type. You can create several field settings based on a single field type. 

Here below a list of field types available and their use:

| Field setting | Use details |
|---|---|
| String | Store a string. No formatting options available. |
| Text | Store a text. TinyMCE let's you format the text as you like.   |
| Asset | Store image. |
| Date | Store a date. |
| Radio | Select one choice amongst a custom set |
| Select | Select one or more choices amongst a custom set |
| Check Box | Select one or more choices amongst a custom set |
| Repeater | Store multiple instances of a field or a collection of fields |


## How to get field content

Every field setting has a unique `slug`. The default `slug` is made of the * structure name + field group name + field setting name *. If it's a child of a `repeater` the slug will include the `repeater` slug as well. You can customise the `slug` as you like keeping in mind that there every `slug` can be attach to only one field setting. 

In order to retrieve a field content you can use a component helper.

In your controller you can access the `component` instance (at the moment `component` is named `page`, but it will change to `component` in the upcoming release):

```Ruby
# controller
@component = Binda:Component.find(1)

# view
@component.get_text('description')
# => 'Hellow world'
```

## Component helpers

Here below a list of helpers. These helpers are methods of the `Binda:Component` and the must be called on an instance in order to work. See [How to get field content](How-to-get-field-content).

| String | |
|---|---|
| `has_text( slug )`| Returns `true/false` |
| `get_text( slug )`| Returns the text. Use [`simple_format`](https://apidock.com/rails/ActionView/Helpers/TextHelper/simple_format) to maintain HTML tags. |

| Text | |
|---|---|
| `has_text( slug )`| Returns `true/false`. |
| `get_text( slug )`| Returns the text. Use [`simple_format`](https://apidock.com/rails/ActionView/Helpers/TextHelper/simple_format) to maintain HTML tags. |

| Asset | |
|---|---|
|`has_image( slug )`| Returns `true/false`.|
|`get_image_url( slug, size )`| Returns the url of the image. The sizes available are `thumb` (200x200), `medium` (700x700), `large` (1400x1400). If no size is provided the method will return the original image size. |
|`get_image_path( slug, size )`| Returns the path of the image. The sizes available are `thumb` (200x200), `medium` (700x700), `large` (1400x1400). If no size is provided the method will return the original image size. |

| Date ||
|---|---|
|`has_date( slug )`| Returns `true/false` |
|`get_date( slug )`| Returns the date in `datetime` format. Use [`strftime`](https://apidock.com/rails/ActiveSupport/TimeWithZone/strftime) to change date format. |

| Repeater ||
|---|---|
|`has_repeater( slug )`| Returns `true/false`|
|`get_repeater( slug )`| Returns an array of repeaters. See next session for more details. |

| Select ||
|---|---|
|`get_select_choices( slug )`| Returns an array with label and value of the selected choice |

| Radio ||
|---|---|
|`get_radio_choice( slug )`| Returns an array with label and value of the selected choice |

| Checkbox ||
|---|---|
|`get_checkbox_choices( slug )`| Returns an array of label/value pairs of all the selected choices. If none is chosen it returns nil |

## Repeaters
Every field settings generate a single field instance. Repeaters are group of fields that can have more than one field instance. On the field setting side you can add to a repeater as many fields as you need. On the component side you have the possibility to create several instances of the same group of fields belonging to that repeater.

An example: imagine you setup a repeater with two children, a string and a asset field.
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

The repeater model `Binda::Repeater` can make use of any of the [helpers methods](#component-helpers) listed above.