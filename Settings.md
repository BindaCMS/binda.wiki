Binda comes with some default preferences.

During the installation process you will be asked to provide the _website name_, _website description_ and the credentials for the default super administrator.

This two preferences can be changed later on inside _Dashboard_ panel visible in the sidebar. 

You can customize the _Dashboard_ panel adding, removing and modifing fields. Open _Dashboard structure_ panel and you will have full access to it. _Dashboard structure_ is visible only to super administrators.

# Behind the scene
_Website name_ and _website description_ are two instance of `Binda::FieldSetting` that belong to a `Binda::Structure` instance named `dashboard`.

The `dashboard` structure can have only one instance of `Binda::Component`.