There are two types of api endpoints. Learner and Staff. To hit a staff endpoint, you must be authenticated as a staff member. You can do this either by generating an api token on the api's page, or by signing in with a ZipCode Wilmington Google account. (This is checked by checking that the principal account signing in is an @zipcodewilmington account. This means that redirected mail accounts should not be able to authenticate)

To hit a student endpoint, you must be authenticated using a github account that is present in the students table. There isn't privileged information that a student endpoint has that a staff account cannot access, but these endpoints are sectioned off as they rely on the user in the Auth guard to be connected to a student. This means that staff accessing these routes will likely experience null pointer errors, so the API will deny the request before that happens.

Once you create a route you should be able to see it after running the command `php artisan route:list`

To create a new route, go to `/routes/api.php` and add a line to the appropriate section. For a staff route, add a route to the group that has the auth.staff guard.

```PHP
Route::middleware(['auth:api', 'auth.staff'])->group(function () {
   ...
});
```

If you are writing a CRUD endpoint you can simply put

```PHP
Route::apiResource('resource', 'ResourcesController');
```

and Laravel will map endpoints to the `index` `show` `store` `update` `destroy` methods in the specified controller. 

For any custom action, the Route class has methods for actions, and the first argument should be the route path and the second argument should be the controller and method written as `Controller@method`

```PHP
Route::get('assessments/{assessment_id}/students', 'AssessmentStudentsController@index');
// You can also use Route::post Route::put Route::patch Route::delete etc.
```

Notably from the above example you can also pass in path variables here. The controller method should take an argument that matches the spelling of this path variable and Laravel will pass it. In this case the path variable is `assessment_id`. You can tell because it is wrapped in curly braces `{...}`

Putting in a route for the learner api is the same, except you want to place them in the group with the auth.student auth guard.

```PHP
Route::middleware(['auth:api', 'auth.student'])->namespace("LearnerApi")->prefix("learner")->group(function () {
    ...
});
```

If you want to not use a controller, you can write a closure function to act as the handler, but this code won't be approved to move into production if there is any reason it should be cached. The 401, root, and 404 pages are all handled using a closure to specifically prevent caching these routes. 