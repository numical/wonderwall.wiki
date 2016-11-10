Initial setup:
```shell
git checkout -b 'introduce-react-router'
npm install --save react-router
```

For the router to have any purpose we need more than one 'page'.  So we rename the `app` component as '`home` and create another called `config`.  We add unit tests for these and when first run via `npm run test:unit`, we get a very useful message telling us about obsolete snapshots and how to fix this via the ``- u` flag.

We can now switch to `app.js` and change the root react element to be a `<Router>` with child `Route`s for each 'page.  We also move the app.js to the `js` folder where it more properly lives.  

(Note: this stage of the development is viewable at [this tag](https://github.com/numical/wonderwall/tree/basic_2_page_routing)).

Now in most apps we would probably use [nested routes](https://github.com/reactjs/react-router-tutorial/tree/master/lessons/04-nested-routes) and associated concepts such as [Active Links](https://github.com/reactjs/react-router-tutorial/blob/master/lessons/05-active-links) but for our humble app we aim only to have the home page and a config page so we will simply place appropriate `Link`s on each component.

At this stage we have real functionality, even if it is not too impressive.  Real functionality means real tests - back to our unit tests (note we are not, yet, doing TDD):

1. remove the `bail` option in the jest configuration;
2. add some enzyme tests for the contents of the pages - we use both Component Constructor and CSS selectors;
3. the latter are easieest used by adding classes to the tags - we are inching towards adding CSS...
4. add a `npm run test:unit:reset` script to clear snapshots when we know they are out of date;
5. speed up the tests by doing a single shallow render in a `beforeAll` Jasmine function.

(Note: this stage of the development is viewable at [this tag](https://github.com/numical/wonderwall/tree/basic_2_page_routing_test)).

Now, everything appears to work but there are several problems at this stage:
* on an unconfigured web server, the routing will work if the in-page links are used but not if non-root url's are used, as the webserver should pass all URL's to the root `index.html` for webpack router to do its magic; (it works on `webpack-dev-server` as we have added the `--history-api-fallback' flag);
* as a consequence, the acceptance test is a sequential set of assertions based on the previous tests' actions; this is _very_ poor design as tests are neither independent nor modular;
* deploying to a root domain (`https://www.mydomain.com/`) will work fine, but not to any sub-domain (`https://www.mydomain.com/subdomain/').

Let's address these issues in turn:

We need a webserver that can pass all URL's to the root.  This may either be an html redirect or a rewrite.  There are three scenarios:
* unit tests: webpack-dev-server - we have already added the `--history-api-fallback' flag to enable this;
* acceptance tests: http-server cannot support this so we need a new test server;
* production: we will assume an [apache](http://httpd.apache.org/) server in production and hence must add a project-specific `.htaccess` file.

For acceptance tests we will use [superstatic](https://www.npmjs.com/package/superstatic) instead of http-server:
```shell
npm i --save-dev superstatic
```
Then add a `superstatic.json` config file that sets the rewrites.  Once in place we can now better structure the acceptance tests.

For production we add a minimal `.htaccess` file that will be copied to the `build` directory and deployed along with the project files.  (Note the `cp` command has been modified to deal with the hidden file).

This leaves the issue of subdomains.  We are going to assume a sub-domain of `wonderwall`.  This stuff is a bit iffy as I'm sure there must be a better way, however these are the required changes:
* modify `app.js` to set a `basename` on the `browserHistory` as explained in [this issue](https://github.com/ReactTraining/react-router/issues/353);
*  add a `publicPath` to the `output` element of `webpack.config.js`;
* modify the `.htaccess` file so that its root is actually the subdomain root;

(Note: this stage of the development is viewable at [this tag](https://github.com/numical/wonderwall/tree/basic_2_page_routing_on_subdomain)).
  
**What about subdomain on acceptance tests..?**


...

...