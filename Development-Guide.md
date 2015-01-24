# Development

This gem contains a dummy spree app in the `spec/dummy` folder. You can use that to test out changes when modifying this gem. Just bootstrap the database and start the server:

```shell
cd spec/dummy
rake db:reset AUTO_ACCEPT=1 && rake spree_sample:load
rails server
```

# Testing

```shell
rake spec
```

If you want to see feature specs in browser (non-headless):

```shell
# requires firefox
WEBDRIVER=selenium rake spec