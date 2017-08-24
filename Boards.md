_Boards_ give you the possibility to have a panel where to list some specific settings. 

A great example of a _board_ is the _Dashboard_. This board is useful to store the generic data which can be used throughout the application, like the website name and description.

You can create as many _boards_ you like and add any field you want. To set up a _board_ go to _Structures_ and create a new _structure_ with type "_board_". The name of the structure will determine also the name of the board. Once created a new tab will appear on the main sidebar. The newly created structure is already populated with the _General Details_ field group which is initially empty. To add new field settings you can decide to edit this field group or create a new field group.

Once ready you can head to the _board_ page by clicking the tab on the main sidebar and populate the fields with your content.

To retrieve _board_ content you can do:

```ruby
@board = Binda::Board.find_by(slug: 'my_board')
```

## Helpers

If you care about performance you can use the `get_board` helper to retrieve the _board_ object. To be able to use this helper you need to include the `::Binda::DefaultHelpers` in `app/controller/application_controller.rb`. This should be already there after the installation, but it's good to know in case you accidentaly delete it.

```Ruby
# app/controller/application_controller.rb
class ApplicationController < ActionController::Base
  include ::Binda::DefaultHelpers
end
```

This method retrieves a **board**. Find specific info in the [technical documentation](http://www.rubydoc.info/gems/binda/Binda%2FDefaultHelpers:get_board). 

With this method you can optimize the query in order to avoid the infamous  [N+1 issue](https://youtu.be/oJ4Ur5XPAF8) by specifing what field types you are going to request in the view. The list of field types available can be found in the [official documentation](https://github.com/lacolonia/binda/wiki/Fields). Field types must be listed as separated strings, lowercase and plural. See the following examples.

```ruby
get_board('my-dashboard')
# return the board

get_board('my-dashboard', { fields: ['strings', 'texts', 'assets', 'selections'] })
# return the board and optimize the query for any of the listed fields related to it
```

_Boards_ can make use of all field helpers. See the [fields documentation](https://github.com/lacolonia/binda/wiki/Fields#helpers) for more information.

## Using console

If you are going to use Rails console you need to know that a _board_ is automatically generated once you create a _structure_ with an `instance_type` of `board`.

Example:

```bash
board_structure = Binda::Structure.create!(name: 'new dashboard', instance_type: 'board')
board = board_structure.board
```