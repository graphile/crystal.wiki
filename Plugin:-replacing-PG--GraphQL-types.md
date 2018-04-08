Thanks to @dwelch2344

https://gitter.im/graphile/postgraphile?at=5aca78ff2b9dfdbc3a6c0c10

```js
const plugins = SplicePgTypeReplacement([...corePlugins, ...pgPlugins])
  const graphileSchema = await createPostGraphileSchema(db, schemaName, {
    pgDefaultRole: defaultRole,
    jwtSecret,
    jwtPgTypeIdentifier: jwtType,
    replaceAllPlugins: plugins
  })
// ... 

const { GraphQLInt, GraphQLFloat } = require('graphql')

function PgTypeReplacementPlugin() {
  const mapping = {
    '20': GraphQLInt,
    '1700': GraphQLFloat
  }

  const fn = function PgTypeReplacement(builder) {
    builder.hook('build', build => {
      const original = build.pgGetGqlTypeByTypeId
      build.pgGetGqlTypeByTypeId = typeId => {
        if (mapping[typeId]) {
          return mapping[typeId]
        }
        return original(typeId)
      }
      return build
    })
  }
  fn.displayName = `PgTypeReplacementPlugin`
  return fn
}
const SplicePgTypeReplacement = originalPlugins => {
  let plugins = [...originalPlugins]
  const idx = plugins.findIndex(e => e.name === 'PgTypesPlugin') + 1
  const part = plugins.splice(0, idx)
  plugins = [...part, ...[PgTypeReplacementPlugin()], ...plugins]
  // plugins.forEach((e, i) => {
  //   console.warn(`${i} ${e.name}`)
  // })
  return plugins
}
```