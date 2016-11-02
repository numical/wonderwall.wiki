Initial setup:
```shell
git checkout -b 'introduce-react'
npm i --save react react-dom
npm i --save-dev babel-core babel-loader babel-preset-es2015 babel-preset-react
```

Babel Setup:
The [Babel](http://babeljs.io/) setup is the most complicated, involving additions to `webpack.config.js` and a new `.babelrc` file.  Essentially follow the instructions [here](http://babeljs.io/docs/setup/) where you choose webpack as your tool of choice.

Once we have the setup, let's use React to say Hello World! now.

Gotcha - index file not copied if using webpack-dev-server.  So...fix later with HtmlWebpackPlugin ...


Run the acceptance tests - they should still pass as they are implementation agnostic.

See [GitHub branch](https://github.com/numical/wonderwall/tree/introduce-react) for the full code.