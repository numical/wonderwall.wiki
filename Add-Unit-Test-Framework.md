Here, our scope is unit tests for the UI.  Hence we will use react-specific libraries [jest](https://facebook.github.io/jest/) and [enzyme](http://airbnb.io/enzyme/). 

Initial setup:
```shell
git checkout -b 'add-ui-unit-test-framework'
npm install --save-dev jest babel-jest react-addons-test-utils enzyme enzyme-to-json
```

Now that we have acceptance and unit tests, we have to think about project structure:
- we will keep acceptance tests in the default `mocha` directory, `test`;
- javascript code will go into `js` directory;
- below this will be separate directories for different types of entity - initially only react `components`;
- below this will be separate directories for each entity - with an `index.js` file for the entry javascript and a `test.js` file for the test.

Consequently we move the component creation function in the existing `app.js` to `js/components/app/index.js` and create a `test.js` file.  This will carrying out two types of tests - conventional assertions using enzyme's [shallow rendering](http://airbnb.io/enzyme/docs/api/shallow.html), and jest's [snapshot tests](http://facebook.github.io/jest/docs/tutorial-react.html#snapshot-testing). 

Then we add a jest configuration section to `package.json` and add a call to `jest` on the unit test script.

Finally there is gotcha as we are using webpack 2.  This version of webpack can automatically handle es6 modules so in `babel.rc` we explicitly turned _off_ babel's conversion of es6 modules to CommonJS format.  However jest runs directly in node so needs this conversion. Thus for the test scenario, we must re-enable Babel's conversion as [detailed here](http://facebook.github.io/jest/docs/tutorial-webpack.html#webpack-2). 

Test the tests by running the appropriate npm scripts. You might note some similarity currently between the unit and acceptance tests.  They are testing the same thing but in very different ways.
 

See [GitHub branch](https://github.com/numical/wonderwall/tree/add-ui-unit-test-framework) for the full code.