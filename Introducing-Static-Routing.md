Initial setup:
```shell
git checkout -b 'introduce-react-router'
npm install --save react-router
```

For the router to have any purpose we need more than one 'page'.  So we rename the `app` component as '`home` and create another called `config`.  We add unit tests for these and when first run via `npm run test:unit`, we get a very useful message telling us about obsolete snapshots and how to fix this via the ``- u` flag.

We can now switch to `app.js` and change the root react element to be a `<Router>` with child `Route`s for each 'page.  We also move the app.js to the `js` folder where it more properly lives.  

(Note: this stage of the development is viewable at [this tag](https://github.com/numical/wonderwall/tree/basic_2_page_routing).

Now in most apps we would probably use [nested routes](https://github.com/reactjs/react-router-tutorial/tree/master/lessons/04-nested-routes) and associated concepts such as [Active Links](https://github.com/reactjs/react-router-tutorial/blob/master/lessons/05-active-links) but for our humble app we aim only to have the home page and a config page so we will simply place appropriate `Link`s on each component.

At this stage we have real functionality, even if it is not too impressive.  Real functionality means real tests - back to our unit tests (note we are not, yet, doing TDD):
1. remove the `bail` option in the jest configuration;
2. add some enzyme tests for the contents of the pages - we use both Component Constructor and CSS selectors;
3. the latter are easieest used by adding classes to the tags - we are inching towards adding CSS...
4. add a `npm run test:unit:reset` script to clear snapshots when we know they are out of date;
5. speed up the tests by doing a single shallow render in a `beforeAll` Jasmine function.

(Note: this stage of the development is viewable at [this tag](https://github.com/numical/wonderwall/tree/basic_2_page_routing_test).

Now there are several problems at this stage
* sub domains
* poor acceptance test - http-server limitations

...

...