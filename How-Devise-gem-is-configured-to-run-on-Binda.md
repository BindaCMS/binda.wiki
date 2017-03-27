Binda uses Devise to manage the login process. This means you cannot add Devise gem to your application `Gemfile` otherwise you'll brake the whole authentication process.

You can update Devise configuration from you application via `config/initilizers/devise.rb`. Don't edit `config.parent_controller` and `config.router_name` otherwise you'll brake the authentication process.

More information on how Devise is set to run inside Binda can be found at [Devise documentation](https://github.com/plataformatec/devise/wiki/How-To:-Use-devise-inside-a-mountable-engine) and on [this useful example](https://github.com/BrucePerens/perens-instant-user/).

- TODO add infromation about customisation.
- TODO make sure all Devise features can work inside Binda's engine.