Sprangular emits the following events:

- cart.add
- cart.empty
- account.login
- account.logout
- loading.start
- loading.end

# Handling events

```coffeescript
# show modal when item added to cart
$scope.$on 'cart.add', ->
  $scope.showModal = true
```