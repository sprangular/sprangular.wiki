Sprangular uses client-side rendering, making it hard for search engines to index content. To make pages indexable, we've added support for [prerender.io](http://prerender.io)

# Configuring

Add the environment variable `PRERENDER_TOKEN`

```shell
export PRERENDER_TOKEN=<your-token>
rails server
```

Or if your using heroku:

```shell
heroku config:add PRERENDER_TOKEN=<your-token>
```

# Viewing prerendered content

For example, to view content for `#!/products`, visit:

https://your-site.tld/?_escaped_fragment_=/products