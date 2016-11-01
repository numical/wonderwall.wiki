Let's start by creating a trivial app, but donlt forget a new git branch first:
```shell
git checkout -b 'minimal-deployable-app'
```

Now create an `app.js` with contents 
```javascript
document.write('My app says Hello World!');
```
Never too early to add linting - we will use [semistandard](https://www.npmjs.com/package/semistandard):
```shell
npm i --save-dev semistandard
```
Now we enhance the `npm` script to calls this as the first part of the tests that are run ahead of the build.

Next we wish to build the javascript.  Of course here we could simply reference `app.js` in the html.  But instead let the html reference a `bundle.js` script file and introduce a (currently unneeded) build process...

It is time for [webpack](https://webpack.github.io/)!
```shell
npm i --save-dev webpack@2.1.0-.beta25
```
Note the specific version as we're going for the Webpack 2 beta.

Now we create a minimal `webpack.config.js` file and call `webpack` in the `npm` build script.

Finally update the htl - get rid of its own content and add a script tag for `bundle.js`.

We can run `npm run build` and see.  Before deploying lets's manually check the built assets (aka `index.html` and `bundle.js`) work together.  The easiest way to do this is to install [http-server](https://github.com/indexzero/http-server).  Normally this is done as a global install:
```shell
npm i -g http-server
```

Run it up and see if your page is correctly served.   If all OK, deploy.

See [GitHub branch](https://github.com/numical/wonderwall/tree/minimal-deployable-app) for the full code, such as it is.