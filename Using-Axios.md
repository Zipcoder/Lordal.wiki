Axios is a promise based http request library for javascript. It is registered in the `resources/js/bootstrap.js` file. 

```javascript
window.axios = require('axios');

window.axios.defaults.headers.common['X-Requested-With'] = 'XMLHttpRequest';
```

This loads the library as well as attaches an auth token to axios for authentication. Because of this configuration, you should be able to make http requests to protected routes and they will resolve as long as you are logged in as an appropriate user. From here you may call axios inside of a method within any VueJS template or any javascript file registered after app.js

```javascript
// example from resources/components/StaffPortal/LabsComponent.vue
mounted() {
    var self = this;
    // Axios is attached to the window and can be called either with window.axios or simply with axios
    window.axios.get('/api/labs')
        .then(function(response) {
            self.assessments = response.data;
        });
}
```

If you want to pass in form data, you may do so by passing it in as a second argument. 

```javascript 
// The following will jsonify the resource and use its key/values as data params
axios.post('url/resource', this.resource)
   .then(response => console.log(response));
```

This should be everything for accessing the Laravel backend, but if you are accessing an outside resource you may wish to override the headers for axios in order to avoid sending auth tokens to 3rd parties. 

https://github.com/axios/axios

```javascript
// removes the header set in app.js
delete window.axios.defaults.headers.common['X-CSRF-TOKEN']

// be careful with this method as the app won't have the x csrf token until the page refreshes
// or until it is replaced. This means it will not be able to access the Laravel backend
axios.get('https://3rdparty-resource')
```

for full documentation, check out https://github.com/axios/axios

