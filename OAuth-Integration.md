You can integrate OAuth login with Facebook, Twitter, Github & Amazon using the [spree_social](https://github.com/spree-contrib/spree_social) gem.

# Setup Instructions

Add `spree_social` to your `Gemfile`:

```ruby
gem 'spree_social', github: 'spree-contrib/spree_social', branch: '2-4-stable'
```

Run bundler & install:

```shell
bundle
rails generate spree_social:install
```

## Setup an Authentication Method

See [spree_social's README](https://github.com/spree-contrib/spree_social/blob/2-4-stable/README.md#spree-setup-to-utilize-oauth-sources) for instructions

## Add links

```slim
// in app/assets/templates/account/signin.html.slim
h1 Sign in with

ul
  li
    a(href="/users/auth/facebook") Facebook
  
  li    
    a(href="/users/auth/twitter") Twitter
```