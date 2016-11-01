```shell
git checkout -b 'add-hot-module-reloading'
```

We first need webpack's development server:
```shell
npm i --save-dev webpack-dev-server@2.1.0-beta.a0
```
Again, note the webpack 2 choice

You must add some config for Webpack - as this is version 2 this is fairly minimal but still has a gotcha - the `output.path` must be absolute so time to `require` the `path` node library.

Now add another `npm` script to run the webpack dev server and give it a go.  Changing your message in `app.js` should automatically be reflected in your local webpage.

See [GitHub branch](https://github.com/numical/wonderwall/tree/add-hot-module-reloading) for the full code.