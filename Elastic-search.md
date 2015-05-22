Sprangular supports flexible search options. This guide will explain how to configure Elastic search and how to use it in your app.

## Install spree_elasticsearch

Add to your `Gemfile`:

```ruby
gem 'spree_elasticsearch', github: 'DynamoMTL/spree_elasticsearch', branch: '2-4-stable'
```

## Configure Spree to use Elastic Search

Add to your `config/initializer/spree.rb`:

```ruby
Spree.config do |config|
  config.searcher_class = Spree::Search::Elasticsearch
end
```

## Setup ES Locally or Remotely

To install locally, see [setup guide](https://www.elastic.co/guide/en/elasticsearch/reference/current/setup.html)
You can verify if you Elastic Search is running by issuing a `curl localhost:9200`

## Configure elastic search server

Add a `config/elasticsearch.yml`

```yaml
defaults: &defaults
  hosts: ["<%= ENV['ELASTIC_SEARCH_URI'] || '127.0.0.1:9200' %>"]
  bootstrap: true

development:
  <<: *defaults
  index: my_app_name_development

test:
  <<: *defaults
  index: my_app_name_test

production:
  <<: *defaults
  index: my_app_name
```

## Create index

You can manually load product data into the search index by running the rake task:

```shell
rake spree_elasticsearch:load_products
```

And you can verify the data was loaded, by issuing a search with `curl`

```shell
curl localhost:9200/your_app_name_development/_search?pretty=true
```

## Setup cron job for building search index

Add `whenever` gem,

```ruby
# in Gemfile, add:
gem 'whenever', require: false
```

Add a `config/schedule.rb`:

```shell
wheneverize .
```

In your `config/schedule.rb` setup a time to run the rake task:

```ruby
# example:
every 1.day, at: '4am' do
  rake "spree_elasticsearch:load_products"
end
```