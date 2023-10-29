Nexi has several configurable elements that you can adjust in `src/config/config.js`, as well as a few other components that you can define within the config directory. 

## App config
As described in the [app structure](https://github.com/tswayne/nexi/wiki/App-structure) doc, the core application configuration file must exist at `src/config/config.js`.  This file location is currently not configurable, however it is the only conventional file location that cannot be changed. 

At the very least, the `config.js` file must export an object:

```javascript
module.exports = {
  someApplicationConfig: 'some-value',
}
```

This object, combined with some [Nexi specific configuration](https://github.com/tswayne/nexi/blob/master/src/config.js#L4), is attached to the application context or passed directly to every Nexi component ([middleware](https://github.com/tswayne/nexi/wiki/Middleware), [controllers](https://github.com/tswayne/nexi/wiki/Controllers), [boot](https://github.com/tswayne/nexi/wiki/Boot), [and decorators](https://github.com/tswayne/nexi/wiki/Context-&-Decorators)).


## Configuring Nexi components
Nexi uses several third party packages for richer functionality within the framework.  Most of these packages are configurable, the ones that are are configurable 