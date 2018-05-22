Community members can write plugins for PostGraphile; this page lists some of them. Issues with these plugins should be directed to the plugin authors, not to this project.

See the [CLI](https://www.graphile.org/postgraphile/usage-cli/) or [library](https://www.graphile.org/postgraphile/usage-library/) docs for how to load plugins.

#### Actively maintained:

- https://github.com/graphile-contrib/postgraphile-plugin-connection-filter - adds a `filter:` arg to connections that offers a more powerful alternative to the built in filtering operations
- https://github.com/mattbretl/postgraphile-plugin-derived-field -  provides an interface for adding derived fields 

Also of interest:

https://github.com/mattbretl/postgraphile-upload-example

#### Unsorted:

- https://github.com/stlbucket/event-phile - "capture designated function calls as re-playable events"
- https://github.com/einarjegorov/graphile-upsert-plugin/blob/master/index.js - adds upsert mutations (WIP)
- https://github.com/singingwolfboy/graphile-build-postgis - PostGIS support (WIP)
- https://github.com/deden/postgraphile-plugin-connection-multi-tenant - "Filtering Connections in PostGraphile by Tenants"

---

These extensions extend PostGraphile in different ways:

- https://github.com/mshick/hapi-postgraphile