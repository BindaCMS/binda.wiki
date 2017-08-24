Here some upgrade instruction.


## Upgrade from 0.0.6 to 0.0.7

### Upgrade Binda gem
```Bash
bundle update
```
Now running `bundle show binda ` you should see version `0.0.7`

### Create first migration
```bash
rails g migration updateBinda
```
```ruby
def change
  add_reference   :binda_settings, :structure, index: true
  add_column      :binda_structures, :instance_type, :string, null: false, default: 'component'
  add_column      :binda_texts, :type, :string

  create_table :binda_choices_selects do |t|
    t.belongs_to :choice, index: true
    t.belongs_to :select, index: true
    t.timestamps
  end

  remove_reference :binda_choices, :selectable, polymorphic: true
  rename_table   :binda_selects, :binda_selections
  rename_table   :binda_choices_selects, :binda_choices_selections
  rename_column  :binda_choices_selections, :select_id, :selection_id
  rename_table   :binda_settings, :binda_boards
end
```
Now run this migration
```bash
rails db:migrate
```

### Setup new dashboard
Run this task. There is everything you need in it.
```Bash
rails binda:upgrade_to_v007
```

### Create second migration:
Now that everything is setup you can delete columns we are not going to use anymore.
```bash
rails g migration removeUselessColumns
```
```ruby
def change
  remove_column   :binda_boards, :content, :text
  remove_column   :binda_boards, :is_true, :boolean, default: false
end
``` 
Run this migration as well
```bash
rails db:migrate
```
