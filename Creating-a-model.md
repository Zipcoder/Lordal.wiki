For complete information on working with models check out the following pages of documentation. 

https://laravel.com/docs/5.7/eloquent

https://laravel.com/docs/5.7/queries

The only special functionality to document here is the BaseModel. The BaseModel in this filters the Eloquent builder to better handle pivot table relationships. This is important for the student assignment submissions relationship because students and assignments are a many to many relationship and the submission attached to a student_assignment is attached to it's pivot table. Normally Laravel doesn't support navigating the pivot table eagerly, but the provider in the app\Providers\EloquentBuilder fixes that. 

The only thing this changes is after running `php artisan make:model Resource` you have to update the signature from `class Resource extends Model` to `class Resource extends BaseModel`

You can also delete the line that says `use Illuminate\Database\Eloquent\Model;` as that is included in the BaseModel. 