When registering a new Javascript library, you first should install it with yarn. If you are familiar with npm, then yarn should be a simple conversion. 

```bash
# install a dependency to dev dependencies
npm install --require-dev some/package
yarn add some/package -D

# install everything in package.json
npm install 
yarn

# run a script
npm run some_script
yarn run some_script
```

for full reference check out https://yarnpkg.com/en/docs/

Once a package is installed, you can either register it in the webpack file or in bootstrap.js. For many packages, you may have to do both. Once you have done that, if you need to simply run the javascript on your page, just run a require statement. If you need to use the package, then you can attach them to your window object. 

```javascript
// bootstrap simply requires you run the bootstrap script
require('bootstrap');

// Axios is a library that is used to be run http requests
// so it should be attached to the window for later use
window.axios = require('axios');

// Axios can now be used throughout the application
window.axios.get('/api/comments');
```

to autoload packages installed with yarn, you may also put them in the mix autoload object.

```javascript
mix.autoload({
    // the library most likely will match whatever you would put into a require statement.
    // if you want to attach the library to the window object to use throughout the app,
    // you may also do so here by simply putting in window.var
    'some-library': ['variablename', 'window.variable']
})
```

This file is also going to be a useful spot for registering custom js and scss files. Ideally the only files that should be compiled here will be the app.scss and app.js files. If you need to install other libraries or compile assets that aren't javascript or scss then they should be added here. If you are installing an scss or javascript library they should be registered in the bootstrap.js or app.scss files. If you are working with a library written in Typescript, Coffeescript, or Less then you may need to add the files to webpack.mix

For full reference to Laravel Mix, check out
https://laravel.com/docs/5.8/mix
