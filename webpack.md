In order to get aurelia-authentication with the authFilter working with webpack, you'll need to use the `includeSubModules` option for the aurelia webpack plugin.

> Some Aurelia modules or plugins have more than 1 file that need to be resolved (for example, when a plugin also contains an html template). By default, only the main file of a module is loaded. Adding this option allows you include extra files in the bundles.
([source](https://github.com/aurelia/webpack-plugin#configuration-options))

```js
new AureliaWebpackPlugin({
  includeSubModules: [
    { moduleId: 'my-aurelia-plugin', include: /optional_regex/, exclude: /optional_regex/ }
  ]
});
```