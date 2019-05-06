To create a controller, run the command
```bash
php artisan make:controller {Controller Name}
```
This will generate a controller in /app/Http/Controllers

The convention being used for naming controllers in this project is by plural resource followed by Controller. The controller for assessments is thus named AssessmentsController. When a relationship controller is being created then the name should be singular parent resources, plural child resources, followed by Controller. The controller that manages the students attached to an assessment is thus named AssessmentStudentsController.

If you are creating a controller for staff, it is ok to put the controller in the Controllers folder. If you are making a controller for the learner api however you should place this in the Controllers/LearnerApi folder.

Front End pages are kept in the Pages folder here, but it is unlikely that you will have to create a new controller there unless you are reorganizing the routes to make more sense. Currently there are two controllers in there that just keep front end pages sorted by students and staff. This section will eventually be removed when the front and back end become decoupled, however for now the simplest strategy for making a new page for the front end will be adding a method to one of those two controllers. 

In your controller you should not be able to create methods. Method names should generally be kept to `index`, `store`, `show`, `update`, and `destroy`. If you need to make a method that is outside of one of those actions, then chances are you need to make an invokable controller or rethink the resource you are working on. 

The API doesn't support any response except for JSON so all methods should return some response using the `response()->json()` helper. 

```PHP
    public function index()
    {
        return response()->json(Assessment::all());
    }
```

If you need to access information from the request, you can pass in the request using Type Hinting. When you type hint a parameter for Laravel, it will autoinject a matching class from the app container meaning you can do dependency injection straight into your method. An example of this might look like

```
    public function store(Request $request)
    {
        $request_variables = $request->all();

        return $request_variables->some_header;
    }
```

If you are using a path variable that matches the name of a resource, you can also type hint that model to make Laravel pass in the model as a parameter as well. 
```PHP
// routes/api.php
Route::action('/students/{student}', 'StudentsController@method');

// StudentsController.php
public function method(Student $student)
{
    $student_name = $student->name;
    $now = \Carbon\Carbon::now();
    return response()->json(['student' => $student_name, 'access_time' => $now]);
}
```

This performs a database call, so if you are going to be querying for relationships you might want to just pass in the id and not let Laravel do the call so you can make the querying more efficient. 

```PHP
// routes/api.php
Route::action('/students/{student_id}', 'StudentsController@method');

// StudentsController.php
public function method($student_id)
{
    $student = Student::with('assessments')->find($student_id);
    $student_name = $student->name;
    $student_assessments = $student->assessments;
    $now = \Carbon\Carbon::now();
    return response()->json(['student' => $student_name,
        'access_time' => $now,
        'assessments' => $student_assessments
    ]);
}
```

For more on models check out https://laravel.com/docs/5.7/eloquent

Lastly, to make an invokable controller, create a controller with the invoke method. 
```PHP
public function __invoke(Request $request) {
    return response()->json(['message' => 'hello']);
}
```

When declaring the route for an invokable controller, you may simply specify the controller without an action and Laravel will run the class as an invokable rather than look for a method action. For more information on __invokable, check out https://www.php.net/manual/en/language.oop5.magic.php#object.invoke

