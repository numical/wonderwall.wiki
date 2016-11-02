Acceptance tests are high-level, implementation-independent tests that prove the application works.
We will use [Selenium](http://docs.seleniumhq.org/) to interact with a browser running the test app, with tests run through the [mocha](http://mochajs.org/) testing framework.

Initial setup:
```shell
git checkout -b 'add-acceptance-test-framework'
npm i --save-dev selenium-webdriver mocha co-mocha
```
Selenium also requires binary drivers for each browser you wish to test against - these are [listed here](http://seleniumhq.github.io/selenium/docs/api/javascript/index.html) and have to be available om your system PATH. 

We install only the `chromedriver` for now by placing it in a `bin` directory off the project root and then setting up a symbolic link in a PATH directory:
```shell
ln -s {project_dir}/bin/chromedriver ~/bin/chromedriver
```

For the tests themselves, we add a `test` directory off the project root and write a test script.
This can then be run by adding an `npm` script `test` that calls `mocha`.

The content of the test script file appears simple, but is using advanced es6 constructs to deal with a fair bit of selenium complexity; [this discussion](http://marmelab.com/blog/2016/04/19/e2e-testing-with-node-and-es6.html) explains what is going on.

A final gotcha is that for the acceptance tests to run the web app must be served up by a local webserver.  Hence the `npm` scripts have to be enhanced so that they:

1. run the build process;
2. then run up a local web server against the built app;
3. then fire off the selenium-based tests;
4. then close all of this in anticipation of further scripts such as `deploy`.

This involves a bit of wrangling but the end solution is fairly neat, thanks to the capabilities of two further npm packages: [http-server](https://www.npmjs.com/package/http-server) and [npm-run-all](https://www.npmjs.com/package/npm-run-all)  

Once all this done, we now have a process that lints, builds, tests and deploys the app.

See [GitHub branch](https://github.com/numical/wonderwall/tree/add-acceptance-test-framework) for the full code.

