# Define a route

Edit your `app/assets/javascripts/sprangular/extraRoutes.coffee` and add the route you want to override. For example:

```coffeescript
angular.module('MyApp').config ($routeProvider) ->

  $routeProvider
    .when '/products',
      controller: 'MyProductsCtrl',
      templateUrl: 'products/index.html'
```

# Define a controller

```coffeescript
# in app/assets/sprangular/controllers/myProducts.coffee
angular.module('MyApp').controller 'MyProductsCtrl', ($scope) ->
  # add whatever you need here
```