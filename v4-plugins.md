PostGraphQL (PostGraphile) v4 is still in alpha, but people have started to experiment with it's [plugin system](https://www.graphile.org/postgraphile/extending/). Here's some plugins that people have made available:

- https://github.com/mattbretl/postgraphile-plugin-connection-filter - adds a `filter:` arg to connections that offers a more powerful alternative to the built in filtering operations
- https://github.com/einarjegorov/graphile-upsert-plugin/blob/master/index.js - adds upsert mutations (WIP)
- https://github.com/singingwolfboy/graphile-build-postgis - PostGIS support (WIP)

See the [CLI](https://www.graphile.org/postgraphile/usage-cli/) or [library](https://www.graphile.org/postgraphile/usage-library/) docs for usage.