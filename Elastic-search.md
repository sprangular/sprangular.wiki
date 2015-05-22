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