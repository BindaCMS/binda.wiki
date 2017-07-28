Install Binda via terminal
```bash
gem install binda
```
alternatively add the gem to your application's Gemfile:
```ruby
gem 'binda', '~> 0.0.6'
```

Then execute:
```bash
$ bundle install
```

Before completing the installation you need to setup the database. If you are going to use Postgres set it up now.

To complete binda installation run the installer from terminal. Binda will take you through a bit of configuration where you will setup the first user and some basic details.
``` bash
$ rails g binda:install
```

Now you are good to go. Good job!

## Multiple installations

**In order to avoid conflicts execute the installer once.** Running the installer for each application environment will cause issues with users' passwords. We recommend to install Binda locally and then copy the local database on each environment.

If you need to re-install Binda and reset initial database settings (such as username and password for example) execute the following command from the application root.

``` bash
$ rails g binda:setup
```

## Specific needs
In order to use Carrierwave to process images you need to run MiniMagik. Please refer to [Carrierwave documentation](https://github.com/carrierwaveuploader/carrierwave#using-minimagick) to find more information.

If you are not going to use Rails default ORM please check [Carrierwave documentation](https://github.com/carrierwaveuploader/carrierwave#datamapper-mongoid-sequel) and [Devise documentation](https://github.com/plataformatec/devise#other-orms).