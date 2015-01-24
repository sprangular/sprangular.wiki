# Manually copying

Copy any template from Sprangular's source to the `app/assets/templates` directory in the host app.
The host app's version always takes presidence.

For example, if you wanted to copy the `products/show.html.slim`:

```shell
cp $(bundle show sprangular)/app/assets/templates/products/show.html.slim app/assets/templates/products/
```

# Copying all templates

You can copy all templates when setting up your app by passing the `--copy-templates` option to the `sprangular:install` generator.

```
rails generate sprangular:install --copy-templates
```