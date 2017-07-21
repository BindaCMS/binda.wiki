You can create a plugin to add new features to Binda. This is the most suitable and correct way to develop a new feature that will be possibly shared and use by everyone in the future.

# How to 

### Create a new plugin
The first step is to create a plugin via the rails command:
```
rails plugin new binda_new_feature -T --dummy-path=spec/dummy --mountable
```
This will create a folder `binda_new_feature` which will also be the name of your plugin (`BindaNewFeature`).

### Add dependencies
Populate `binda_new_feature.gemspec` with dependencies and replace every `TODO` with a content that makes sense.
```
$:.push File.expand_path("../lib", __FILE__)

# Maintain your gem's version:
require "binda_new_feature/version"

# Describe your gem and declare its dependencies:
Gem::Specification.new do |s|
  s.name        = "binda_new_feature"
  s.version     = BindaNewFeature::VERSION
  s.authors     = ["Mr Smith"]
  s.email       = ["my@mail.com"]
  s.homepage    = "http://domain.com"
  s.summary     = "Binda New Feature is plugin for Binda CMS"
  s.description = "Use this plugin to enable new feature in your application"
  s.license     = "MIT"

  s.files = Dir["{app,config,db,lib}/**/*", "MIT-LICENSE", "Rakefile", "README.md"]

  s.add_dependency "rails",                                ">= 5.0", "< 5.2"

  s.add_dependency "binda",                                "~> 0.0"

  # Dummy app suite
  s.add_development_dependency "listen",                   "~> 3.1"
  s.add_development_dependency "pg",                       "~> 0.21"

  # Test suite
  s.add_development_dependency "pry-rails",                "~> 0.3.5"
  s.add_development_dependency "rspec-rails",              ">= 3.5",       "< 3.7"
  s.add_development_dependency "autoprefixer-rails",       "~> 7.1"
  s.add_development_dependency "capybara",                 "~> 2.14"
  s.add_development_dependency "factory_girl_rails",       "~> 4.8"
  s.add_development_dependency "database_cleaner",         "~> 1.6"

  # Documentation suite
  s.add_development_dependency "yard",                     "~> 0.9"
end
```

Make sure all dependencies are versioned in order to avoid issues due to deprecation in future releases.

### Setup dummy app
Update the `spec/dummy/config/database.yml` replacing `sqlite3` with `postgresql`.
```
default: &default
  adapter: postgresql
  pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 5 } %>
  timeout: 5000
  host: localhost

development:
  <<: *default
  database: binda_new_feature_development

# Warning: The database defined as "test" will be erased and
# re-generated from your development database when you run "rake".
# Do not set this db to the same as development or production.
test:
  <<: *default
  database: binda_new_feature_test
```

### Setup test
Before running any test you need to setup Rspec files.
```
rails generate rspec:install
```
This generates the Rspec files inside `spec` folder. From your plugin root you can now run 
```
rspec
```
it should return something like: 
> No examples found. 
>
> 0 examples, 0 failures
which is totally fine as you haven't set anything.

Before coding anything make sure you complete the following steps: 

1) Tell `config.generators` to use Rspec:
```
module BindaNewFeature
  class Engine < ::Rails::Engine
    isolate_namespace BindaNewFeature

    config.generators do |g|
      g.test_framework :rspec
    end
  end
end
```
This makes sure Rails creates a spec every time you generate something with `rails g` command (be it a model, controller or scaffold).

2) change a line in `spec/rails_helper.rb`
```
# require File.expand_path('../../config/environment', __FILE__)
# should be changed to
require File.expand_path('../dummy/config/environment', __FILE__)
```

3)
Create db and run migrations. There is no need to set any postgres role/user so you just need:
```
cd spec/dummy
rails db:create
rails db:migrate
```

### See if it works
Let's create a fake controller to see if the plugin works.
```
rails g controller foos --no-assets
```
This command create a controller called `Foos` and, we have done everything correctly, we should have a spec ready to be populated with tests in `spec/controllers/binda_new_feature/foos_controller_spec.rb`.

Lets add a test to that spec:
```
require 'rails_helper'

module BindaMultilanguage
  RSpec.describe FoosController, type: :controller do
    it 'returns foo' do
    end
  end
end
```