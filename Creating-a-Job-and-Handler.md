A general Laravel Job can be created using `php artisan make:job` Any data needed for the job should be passed in when it is dispatched, and the job should be handled by a supervisor running `php artisan queue:work`. The implementation for handling a job should be in the Job's handle() function. 

Workers can be set up on the server running Laravel, however Forge will allow a worker to automatically be spun up. For complete information on standard jobs

For complete information on setting up Jobs and using Queues, check out
https://laravel.com/docs/5.7/queues

A job should be able to be handled by Laravel's worker's, however if this is not possible for either security reasons or technical reasons you can send it to a queue and not allow PHP to handle the job. The issues with this is that Laravel stores jobs in a queue using php encoding. This is designed to allow the job queue to store php objects and not have to reprocess them from JSON. For integrating with 3rd party handlers though this is not a good idea. To handle this, a custom dispatcher has been written in the app\Bus folder. To implement it do the following

```PHP
// add this to the top of your job class
use App\Bus\PendingRawDispatch;

// in your class add the following lines
public $payload;

/**
 * Dispatch the job with the given arguments.
 *
 * @return \Illuminate\Foundation\Bus\PendingDispatch
 */
public static function dispatch()
{
    return (new PendingRawDispatch(new static(...func_get_args())))
        ->onConnection(\Config::get('queue.no_handle'));
}
```

This will force the api to dispatch raw data rather than php encoded data meaning you can read the data in other handlers written in PHP, GO, Java, Python, etc. You just need to add relevant data to the `$payload` variable and the data will be placed in your job queue. This also marks the connection to go to the queue with no handler. The default queue where other jobs will go will be handled by Laravel's Job Runner

```PHP
    public function __construct(Student $student)
    {
        $this->payload = json_encode([
            "student_name" => $student->user->name,
            "github_id" => $student->github_username,
        ]);
    }
```

Lastly add an error message to the handle function to ensure that this method isn't being called 

```PHP
    /**
     * Execute the job.
     *
     * @return void
     */
    public function handle()
    {
        \Log::error("This job should not be handled by Laravel");
    }
```

Generally if the job isn't being handled by Laravel, then the job should be sent to a queue service such as SQS to ensure that a Job is only handled once. If Laravel will handle it, then sending the job to the database queue should be fine as Laravel also handles ensuring a job is processed exactly once. 