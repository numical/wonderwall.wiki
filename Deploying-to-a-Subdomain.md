This step is to enable react routing on a subdomain (we will use 'wonderwall') and enable this is in all the runtime environments this project uses:
* development: `webpack-dev-server`;
* __not__ unit testing: this is at component level and we follow the 'do not test what you do not own' principle;
* acceptance tests: running against the [superstatic](https://www.npmjs.com/package/superstatic) web server;
* production: running against apache http server.  

## Note(s)
This step proved proved tricky.  Getting all the bits to work together proved to be a frustrating exercise as there was no canonical resource on the web to reference.  Do not treat this as one either!  Two further points:
* once the react-router changes were made, the easiest bit was the production deploy: a simple change to `.htaccess` was all that was required;
* much of the pain can be avoided if you are satisfied with using `hashHistory` rather than `browserHistory` for the react routing; apparently this simply works without all the fiddly configuration required for `browserHistory`.

So with those notes, this is what we do:

First, configure react router's `browserHistory` with a `basename`.  This involves using some factory methods from the `react-router` and `history` modules.

Second, set `webpack`'s `output.publicPath` to the subdomain.

Third, modify `.htaccess` so that the root is `/wonderwall/` instead of `/`.

That was easy! And all that is required for the subdomain to work in production.

Now, for the `webpack-dev-server` add the `historyApiFallback` flag in `webpack.config.js`.  Contrary to thee [official webpack docs](https://webpack.github.io/docs/webpack-dev-server.html#the-historyapifallback-option), set this simply to `true`, do __not__ set the `index` or any `rewrite` options.

For the acceptance testing, add the subdomain to the URL's that webdriver opens.  Then add some `rewrite` settings in `superstatic.json` to ensure the acceptance test server supports these.  The current settings are rather brittle and are a risk once we get onto multiple, dynamically named scripts.  Cross that bridge when we get there.

And that should be it. Now both the in-app links work and direct URL's should work in any runtime environment we have so far used.

A final note: whilst getting all of this to work, we had to revert to debugging both our app and the `superstatic` server itself.  This has resulted in an additional `webpack.config.js` option `debug` fired by the npm script `build:debug`.  

The code can be found on this [branch](https://github.com/numical/wonderwall/tree/deploy-to-subdomain). 