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
  hosts: ["127.0.0.1:9200"]
  bootstrap: true

development:
  <<: *defaults
  index: my_app_name_development

test:
  <<: *defaults
  index: my_app_name_test

production:
  hosts: ["<production url here>"]
  bootstrap: true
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

## Filtering your app

Sprangular supports many filtering options, they are passed as query string params to `/products` or `/t/*` urls.

Available parameters:

- `keywords` - free text search, example: `/products?keywords=shirt`
- `taxon` - the base taxon, example: `/t/shirt` or `/products?taxon=shirt`
- `taxons` - list of taxons (hash), example: `/products?taxons[1]=2,3,4&taxons[33]=13,34`
- `optionTypes` - list of options type/values (hash), example: `/products?optionTypes[1]=2,3,4&optionTypes[33]=13,34`
- `properties` - list of properties (hash), example: `/products?properties[screen]=15in`
- `price_min` - minimum price, example: `/products?price[min]=100`
- `price_max` - maximum price, example: `/products?price[max]=1000`
- `sorting` - the sort direction, available options: `name_asc`, `name_desc`, `price_asc`, `price_desc`, `score`
- `page` - the page number, default is 1
- `per_page` - the number returned by page, the default is `Spree::Config.products_per_page`