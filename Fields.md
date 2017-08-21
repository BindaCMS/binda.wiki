Every _field setting_ is based on a field type. You can create several field settings based on a single field type. 

Here below a list of field types available and their use:

| Field setting | Use details |
|---|---|
| String | Store a string. No formatting options available. |
| Text | Store a text. TinyMCE let's you format the text as you like.   |
| Asset | Store image. |
| Date | Store a date. |
| Radio | Select one choice amongst a custom set |
| Selection | Select one or more choices amongst a custom set |
| Check Box | Select one or more choices amongst a custom set |
| Repeater | Store multiple instances of a field or a collection of fields |


## How to get field content

Every field setting has a unique `slug`. The default `slug` is made of the * structure name + field group name + field setting name *. If it's a child of a `repeater` the slug will include the `repeater` slug as well. You can customise the `slug` as you like keeping in mind that there every `slug` can be attach to only one field setting. 

In order to retrieve a field content you can use one of the following helpers.

Let's say you want to get a specific field from a `component` instance:

```Ruby
# controller
@component = Binda::Component.find(1)

# view
@component.get_text('description')
# => 'Hellow world'
```

This helpers will work for any instance of `Binda::Component`, `Binda::Board` and `Binda::Repeater`.

## Helpers

Here below a list of helpers. 

You can retrieve field content from a instance of `Binda::Component`, `Binda::Board` or `Binda::Repeater`. See [How to get field content](How-to-get-field-content).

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

| Selection ||
|---|---|
|`get_selection_choice( slug )`| Returns an hash with label and value of the selected choice |

| Radio ||
|---|---|
|`get_radio_choice( slug )`| Returns an hash with label and value of the selected choice |

| Checkbox ||
|---|---|
|`get_checkbox_choices( slug )`| Returns an hash of label/value pairs of all the selected choices |

If you want more information check the [gem documentation](http://www.rubydoc.info/gems/binda/FieldableHelpers).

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

The repeater model `Binda::Repeater` can make use of any of the [helpers methods](#component-helpers) listed above.