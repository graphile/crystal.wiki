Install the graphql-disable-introspection package:

`npm install graphql-disable-introspection`

Add this as a server plugin to Postgraphile:

```javascript
import {postgraphile, makePluginHook} from 'postgraphile';
import NoIntrospection                from 'graphql-disable-introspection';

const DisableIntrospectionServerPlugin = 
{
    ['postgraphile:validationRules:static'](rules)
    {
        return [...rules, NoIntrospection];
    }
};

const app = express();

app.use(
  postgraphile(
    process.env.DATABASE_URL || "postgres://user:pass@host:5432/dbname",
    "public",
    {
        pluginHook: makePluginHook([DisableIntrospectionServerPlugin])
    }
  )
);

app.listen(process.env.PORT || 3000);
```