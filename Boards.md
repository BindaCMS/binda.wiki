_Boards_ give you the possibility to have a panel where to list some specific settings. 

A great example of a _board_ is the _Dashboard_. This board is useful to store the generic data which can be used throughout the application, like the website name and description.

You can create as many _boards_ you like and add any field you want. To set up a _board_ go to _Structures_ and create a new _structure_ with type "_board_". The name of the structure will determine also the name of the board. Once created a new tab will appear on the main sidebar. The newly created structure is already populated with the _General Details_ field group which is initially empty. To add new field settings you can decide to edit this field group or create a new field group.

Once ready you can head to the _board_ page by clicking the tab on the main sidebar and populate the fields with your content.

To retrieve _board_ content you can do:

```ruby
@board = Binda::Board.find_by(slug: 'my_board')
```

The you can use all field helpers 