[React](https://facebook.github.io/react/) is currently the smartest way of creating JavaScript UI's (*cue flame wars*).  It based on some very clever rethinking of best practice.  However its implementation does require more of the build process as the [Babel](https://babeljs.io/) transpiler is required. 

Initial setup:
```shell
git checkout -b 'introduce-react'
npm i --save react react-dom
npm i --save-dev babel-core babel-loader babel-preset-es2015 babel-preset-react
```

Babel requires further setup, involving additions to `webpack.config.js` and a new `.babelrc` file.  Essentially follow the instructions [here](http://babeljs.io/docs/setup/) where you choose webpack as your tool of choice.

Once we have the setup, let's use React to say Hello World! now.  We will update `index.html` to have a `<div>` that React will render into.  Then we remove the very naughty `document.write` from `app.js` and instead have it instantiate the very simplest possible React application.

We can use `webpack-dev-server` run via ``npm run start` to check this works.  A Gotcha! - the index file is not copied if using webpack-dev-server.  Copy manually for now.

Once you have it running you can then try out the full `npm run build` process (which _will_ copy the correct html file).  This will run the acceptance tests - they should still pass as they are implementation agnostic.

Finally you can run `npm run deploy`.

See [GitHub branch](https://github.com/numical/wonderwall/tree/introduce-react) for the full code.