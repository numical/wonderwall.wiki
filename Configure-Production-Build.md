The naive webpack build has ended up requiring **700KB+** in order to say 'Hello World!'.  That is worse than a Microsoft Word file!

So now we need plumb the murky depths of Webpack configuration.  An immediate disclaimer and a warning:

**The Disclaimer:**
Almost all of what we do below can be achieved with the simple CLI argument `webpack -p`. However, by doing this the hard way, we can learn what is going on under the scenes _and_ create a slightly smaller deploy than this simple flag.

**The Warning:**
This is all Webpack2 stuff so might appear different to much of what is out there on the web (including the current offical dcumentation).

So initial setup, as always:
```shell
git co -b 'production-build'
```

Then we split the webpack configuration into 'dev' and a 'prod' options.  In Webpack2 the `webpack.config.js` can return a function so we use some idiomatic javascript within this file to make the differences very clear.  

The primary difference is to add and configure several of the `webpack.optimize` plugins.  We also add a few other bells and whistles to reduce screen clutter, select an optimal sourcemap option for debugging, etc.

The end result is `bundle.js` reduced from 700kB+ to 147kB (for reference `webpack -p` gives 155kB).    

See [GitHub branch](https://github.com/numical/wonderwall/tree/production-build) for the full code.