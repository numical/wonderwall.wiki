Initial setup:
```shell
git checkout -b 'introduce-react-router'
npm install --save react-router
```

For the router to have any purpose we need more than one 'page'.  So we rename the `app` component as '`home` and two more called `config` and `notfound`.  We add unit tests for these and when first run via `npm run test:unit`, we get a very useful message telling us about obsolete snapshots and how to fix this via the ``- u` flag.  For convenience we add an `npm` script `test:unit:reset` that includes this flag.

We can now switch to `app.js` and change the root react element to be a `<Router>` with child `Route`s for each component.  We also move the app.js to the `js` folder where it more properly lives.  

Now in most apps we would probably use [nested routes](https://github.com/reactjs/react-router-tutorial/tree/master/lessons/04-nested-routes) and associated concepts such as [Active Links](https://github.com/reactjs/react-router-tutorial/blob/master/lessons/05-active-links) but for our humble app we aim only to have the home page, a config page and a 'not found' page so we will simply place appropriate `Link`s on each component.

At this stage we have real functionality, even if it is not too impressive.  Real functionality means real tests - back to our unit tests (note we are not, yet, doing TDD):

1. remove the `bail` option in the jest configuration;
2. add some enzyme tests for the contents of the pages - we use both Component Constructor and CSS selectors;
3. the latter are easiest used by adding classes to the tags - we are inching towards adding CSS...
4. speed up the tests by doing a single shallow render in a `beforeAll` Jasmine function.

Now, everything appears to work but there are two problems at this stage:
* on an unconfigured web server, the routing will work if the in-page links are used but not if non-root url's are used, as the webserver should pass all URL's to the root `index.html` for webpack router to do its magic; 
* as a consequence, the acceptance test is a sequential set of assertions based on the previous tests' actions; this is _very_ poor design as tests are neither independent nor modular;

Let's address these issues in turn:

We need a webserver that can pass all URL's to the root via an HTTP rewrite.
* unit tests: webpack-dev-server - add the `history-api-fallback` flag in `webpack.config.js` to enable this;
* acceptance tests: http-server cannot support this so we need a new test server;
* production: we will assume an [apache](http://httpd.apache.org/) server in production and hence must add a project-specific `.htaccess` file with the necessary rewrite rules.

For acceptance tests we will use [superstatic](https://www.npmjs.com/package/superstatic) instead of http-server:
```shell
npm i --save-dev superstatic
```
Then add a `superstatic.json` config file that sets the rewrites.  Once in place we can now better structure the acceptance tests.

For production we add a minimal `.htaccess` file that will be copied to the `build` directory and deployed along with the project files.  (Note the `cp` command has been modified to deal with the hidden file).

Now for the acceptance tests: these are rewritten to produce groups of (rather repetitive) tests per page.

Everything should now work and can be seen at [this branch](https://github.com/numical/wonderwall/tree/introduce-react-router). 




...

...