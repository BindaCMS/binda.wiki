Any contribution is more than welcome.

To contribute [fork this project](https://github.com/lacolonia/binda/wiki/_new#fork-destination-box) and clone the fork in your local machine. There you are free to experiment following this principles:
- before diving into the code [open a issue](https://github.com/lacolonia/binda/issues/new) to explain what you 'd like to do
- don't add gem dependencies unless it's absolutely necessary
- keep it simple and be DRY
- add [tests](#how-to-test)
- comment your code following [Yard guidelines](http://www.rubydoc.info/gems/yard/file/docs/GettingStarted.md) principles (use `yard server --reload` to see the HTML version at `http://localhost:8808` and, while server is running you can update the doc via `yard doc` on a different command line window)
- add/update documentation and “how-to” articles to Wiki
- if you are not adding a core feature consider writing a plugin instead
- improve and/or add new I18n translations
- when fixing a bug, provide a failing test case that your patch solves

# How to work locally
To see what you are actually doing you can make use of the **dummy application** which is shipped with Binda.

```
cd spec/dummy
rails g binda:install
```

In order to make the dummy application flexible Binda's settings aren't save in the repository, which means that every time you clone the Binda repository you will need to run the installer again on a clean database.
Here the files/folders which are ignored by `.gitignore`:

```
spec/dummy/db/migrate/
spec/dummy/db/schema.rb
spec/dummy/config/initializers/devise.rb
spec/dummy/public/uploads/
spec/dummy/log/*.log
spec/dummy/tmp/
```

If you need to reset your database:
```
cd spec/dummy
rails db:drop
rails db:create
rails g binda:setup
```

# How to test
Binda use RSpec, FactoryGirl and Capibara to run tests. You can find all specs in `spec` folder. 

Some specs are run against the database. If you haven't installed Binda on the dummy application yet run:
```
rails db:migrate RAILS_ENV=test
```

If you have already installed Binda on the dummy application run this line instead:
```
rails db:schema:load RAILS_ENV=test
```

Then just run RSpec every time you update the specs:
```
rpsec
```