# Create a spree extension

```shell
spree extension example
```

# Add folders

```shell
mkdir -p app/assets/templates \
         app/assets/javascripts/sprangular/example/controllers
```

# Create a Angular module

It can depend on Sprangular if needed:

```coffeescript
# in app/assets/javascripts/sprangular/example/module.coffee
angular.module('Example', ['Sprangular'])
```

# Create a Route

```coffeescript
# in app/assets/javascripts/sprangular/example/routes.coffee
angular.module('Example')
       .config ($routeProvider) ->
         
         $routeProvider.when '/test',
           controller: 'TestCtrl'
           templateUrl: 'test/index.html'
```

# Create a Controller

```coffeescript
# in app/assets/javascripts/sprangular/example/controllers/test.coffee
angular.module('Example').controller 'TestCtrl', ($scope) ->
  $scope.message = "Hello World!"
```

# Create a Template

```slim
// app/assets/templates/test/index.html.slim
h1(ng-bind="message")
```