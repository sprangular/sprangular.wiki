
This is a short tutorial for creating a Sprangular extension.

To see a fully working extension, check out the [sprangular_static_content](https://github.com/sprangular/sprangular_static_content) gem.

We will create a module called `Sprangular.Example`, with one route `/test` which will use a controller named `TestCtrl`.

# Create a Spree extension

```shell
spree extension example
mv spree_example sprangular_example
cd sprangular_example
mv spree_example.gemspec sprangular_example.gemspec
rm -rf app/assets/javascripts/spree app/assets/stylesheets/spree lib/generators
```

## Add folders

```shell
mkdir -p app/assets/templates \
         app/assets/javascripts/sprangular/example/controllers
```

## Define an Angular module

It can depend on Sprangular if needed:

```coffeescript
# in app/assets/javascripts/sprangular/example/module.coffee
angular.module('Sprangular.Example', ['Sprangular'])
```

## Define Routes

```coffeescript
# in app/assets/javascripts/sprangular/example/routes.coffee
angular.module('Sprangular.Example')
       .config ($routeProvider) ->
         
         $routeProvider.when '/test',
           controller: 'TestCtrl'
           templateUrl: 'test/index.html'
```

## Define Controllers

```coffeescript
# in app/assets/javascripts/sprangular/example/controllers/test.coffee
angular.module('Sprangular.Example').controller 'TestCtrl', ($scope) ->
  $scope.message = "Hello World!"
```

## Add a Template

```slim
// app/assets/templates/test/index.html.slim
h1(ng-bind="message")
```

## Define a manifest js

This manifest js will be used by the host app to require all the js at once.

```js
// in app/assets/javscripts/sprangular/example.js

//= require example/module
//= require example/routes
//= require_tree example/controllers
```

# Use in host app

## Update Gemfile

```ruby
gem 'sprangular_example', github: 'me/sprangular_example'
```

## Add dependency to asset pipeline

```javascript
// in application.js
...
//= require sprangular
//= require sprangular/example
...
```

## Add angular dependency

```coffee
# in app/assets/javascripts/sprangular/host.coffee

angular.module 'YourApp', ['Sprangular', 'Sprangular.Example']
```

## Test it out

Visit `#!/test` to see the results.