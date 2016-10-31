A minimal webpage but fully deployable.

Start with its own git branch and initialise an npm `package.json` file:
```shell
git checkout -b 'minimal-deployable-page'
mkdir static
mkdir build
npm init
```

Add a trivial 'Hello World' HTML5 webpage to `static`

Create a `build` script in `package.json` that simply copies this file to `build`.  About the simplest 'buid' process one can have!

Now create a `deploy` script to ftp this file to the cloud-based server.  FTP is faff so time for our first dependency: [ftpsync](https://github.com/evanplaice/node-ftpsync) - a relatively alpha-quality node wrapper for FTP.  Good enough for now.
```shell
npm i --save-dev ftpsync
```

Add a few npm niceties:
* `preXXX` and `postXXX` scripts to link tasks and display some useful human-readable progress;
* put security credentials in `.npmrc` file so not uploaded to GitHub. 

No tests as yet as too trivial.

Run scripts and it works!

See [GitHub branch](https://github.com/numical/wonderwall/tree/minimal-deployable-page) for the full code, such as it is.