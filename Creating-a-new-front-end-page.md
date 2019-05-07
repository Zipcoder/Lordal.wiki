All of the pages on this site are made with VueJS templates. All of the templates for the Staff Portal can be found under `resources/js/components/StaffPortal` and all of the ones for the Student Portal can be found under `resources/js/components/StudentPortal`. Currently there isn't much organization here though that may be prone to change in the near future. 

To create a new component simply create a file in the appropriate folder with the extension `.vue` and then register it. To register it go to the file `resources/js/app.js`. There you should see in this file a bunch of code that bootstraps the applications front end. Among these should be a bunch of lines that begin with `Vue.component(....)`. These are the lines that are registering all of the Vue components. Simply use the component method to register your Vue. The first argument will be the html tag you will use to use this component and the second argument should be the class.

```Javascript
Vue.component('tag', require('path/to/component')
```

Then in your blade or other Vue component you can place that tag. 

```HTML
<h1> This is my component </h1>
<tag></tag>
```

Using Vue you can pass in properties to be used on the front end. For example, in the show student page, the back end Laravel code makes a database call for a student. 

```PHP
    public function student($student_id) {
        return view('show_student')
            ->with(['student_id' => $student_id]);
    }
```

and on the front end in `resources/views/show_student.blade.php`

```HTML
@extends('layouts.app')

@section('content')
    <view-student :student_id="{{$student_id}}"></view-student>
@endsection
```

This is passed in the student_id prop, and then used for displaying data. 

For full reference of using Laravel Blade to pass in properties, read over this documentation. 
https://laravel.com/docs/5.7/blade

This documentation won't go further than showing how to pass a property with blade because the ultimate goal of this app is going to be moving the front and back end away from each other. Using blade for more than passing basic pieces of data will make migrating more difficult so avoid doing so if it is at all possible. 

