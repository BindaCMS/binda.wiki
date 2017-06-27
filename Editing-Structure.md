The first thing you might do is to create a `Structure` for you first set of components. Once created you will be able to add as many istances as you need. Every `Structure` has a list of categories that can be applied to your components. This list is available only for this specific `Structure`. 

Let's say you created a `Structure` which called *My first component*, to retrieve the list of components use the following line:

```Ruby
# if you have installed friendly_id gem in your application you can do:
@components = Binda:Structure.friendly.find('my-first-component').components

# if you don't want to install it you can do:
@components = Binda:Structure.where("slug = 'my-first-component'").first.components
```