We will use [karma](https://karma-runner.github.io) as our test runner.

Initial setup:
```shell
git checkout -b 'add-acceptance-test-framework'
npm i --save-dev karma karma-chrome-launcher karma-firefox-launcher karma-jasmine jasmine
./node_modules/.bin/karma init
```

Karma's `init` command generates a basic configuration. You may find that linting requires some formatting changes to the generated `karma.config.js` file.
