Add this as a plugin to Postgraphile:

```javascript
module.exports = builder => {
  builder.hook('build', build => {
    const oldPAR = build.pgPrepareAndRun;
    build.pgPrepareAndRun = (pgClient, text, values, ...rest) => {
      return oldPAR(pgClient, `/* HELLO! */ ${text}`, values, ...rest);
    }
  });
};
```