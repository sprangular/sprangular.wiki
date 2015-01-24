Sprangular uses client-side rendering, to make pages indexable to search engines we've added support for [prerender.io](http://prerender.io)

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