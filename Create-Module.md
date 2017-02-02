## Creating your own module
## Step 1
### Create new module

    php artisan make:module [module_name]
## Step 2
### Create Migrations

    php artisan make:module:migration [module_name] [migration_name]
## Step 3
### Run the migrations

    php artisan module:migrate [module_name]
## Step 4
### Create Model

You should add fillable array because the creating and updating for this model will only use the columns in this array.

Make sure to update the boot function to register the model observer.

    public static function boot()
    {
        parent::boot();
        parent::observe(\App::make('App\Modules\V1\[Module_name]\ModelObservers\[Model_name]Observer'));
    }

The client can send time zone difference in the request header (time-zone-diff), add the following code to dates attributes to calculate time zone difference if it was sent in the request headers.

    public function getCreatedAtAttribute($value)
    {
        return \Carbon\Carbon::parse($value)->addHours(\Session::get('timeZoneDiff'))->toDateTimeString();
    }

    public function getUpdatedAtAttribute($value)
    {
        return \Carbon\Carbon::parse($value)->addHours(\Session::get('timeZoneDiff'))->toDateTimeString();
    }

    public function getDeletedAtAttribute($value)
    {
        return \Carbon\Carbon::parse($value)->addHours(\Session::get('timeZoneDiff'))->toDateTimeString();
    } 
same go for any other custom dates.
## Step 5
### Create Model Observers
Model observers holds the events for the model, first create ModelObservers folder and add observers for the desired model in that folder.

Model observers class example

    class LogObserver {

     public function saving($model)
     {
         //
     } 
 
     public function saved($model)
     {
         //
     }

     public function creating($model)
     {
         //
     }

     public function created($model)
     {
         //
     }

     public function updating($model)
     {
         //
     }

     public function updated($model)
     {
         //
     }

     public function deleting($model)
     {
         //
     }

     public function deleted($model)
     {
         //
     }

    }
## Step 6
### Create Repositories
Repositories hold the logic for the controllers.Create Repositories folder and add repository class for the desired model.

Naming your repository should follow these rules
* The name of the model should be singular and first character is upper case following Repository.php Ex: for users model the repository should be => UserRepository.php

Repository must extends App\Modules\V1\Core\AbstractRepositories\AbstractRepository then define the implementation of the abstract method getModel.

gettModel method only return the namespace of the model related to this repository;

Then you can call this repository from the core class bay calling

    \Core::users()
## Step 7
### Create Controller

    php artisan make:module:controller [module_name] [controller_name]
Controller must extends App\Modules\V1\Core\Http\Controllers\BaseApiController then add this property 

    protected $model = [name of the model called from the core class];

Ex: for users repository we access the rep by calling

    \Core::users()

so the model property in the controller should be

    protected $model = 'users';

you can add your validation rules for the save method in that array

    protected $validationRules     = [
    'email'    => 'required|email|unique:users,email,{id}',
    'password' => 'min:6'
    ];
## Step 8
### Create Routes

Now you have some basic rest operations (list, find, search, paginate, delete, restore, first, findby, paginateby, save, deleted), and the controller need to be linked with routes.

First you should prefix your routes like this 
    Route::group(['prefix' => 'v1/[name_of_module]']
For Ex the Acl module route perfix is
    Route::group(['prefix' => 'v1/acl']
Now add another prefix for every controller
    Route::group(['prefix' => [controller_prefix]], function() {
For Ex the UsersController route perfix is
    Route::group(['prefix' => 'users']
Then add the default routes

                 /**
		 * Get requests.
		 */
		Route::get('/', 'UsersController@index');
		Route::get('find/{id}', 'UsersController@find');
		Route::get('search/{query?}/{perPage?}/{sortBy?}/{desc?}', 'UsersController@search');
		Route::get('paginate/{perPage?}/{sortBy?}/{desc?}', 'UsersController@paginate');
		Route::get('delete/{id}', 'UsersController@delete');
		Route::get('restore/{id}', 'UsersController@restore');

		/**
		 * Post requests.
		 */
		Route::post('first', 'UsersController@first');
		Route::post('findby/{sortBy?}/{desc?}', 'UsersController@findby');
		Route::post('paginateby/{perPage?}/{sortBy?}/{desc?}', 'UsersController@paginateby');
		Route::post('save', 'UsersController@save');
		Route::post('deleted/{perPage?}/{sortBy?}/{desc?}', 'UsersController@deleted');
Replace the UsersController with your controller
## Step 9
### Creating permissions

Each rest api must have permission and to access that permission the user should be in the group that has this permission.

By default the package come with admin account that has all permissions with email admin@user.com and pass 123456.

To add your permissions create a migration that insert your permissions in permissions table.

Ex: the users model permissions (replace the model with yours in the controller property model)

                     DB::table('permissions')->insert(
        	      [
        		/**
        		 * Users model permissions.
        		 */
	        	[
	        	'name'       => 'save',
	        	'model'      => 'users',
	        	'created_at' => \DB::raw('NOW()'),
	        	'updated_at' => \DB::raw('NOW()')
	        	],
	        	[
	        	'name'       => 'delete',
	        	'model'      => 'users',
	        	'created_at' => \DB::raw('NOW()'),
	        	'updated_at' => \DB::raw('NOW()')
	        	],
	        	[
	        	'name'       => 'find',
	        	'model'      => 'users',
	        	'created_at' => \DB::raw('NOW()'),
	        	'updated_at' => \DB::raw('NOW()')
	        	],
	        	[
	        	'name'       => 'list',
	        	'model'      => 'users',
	        	'created_at' => \DB::raw('NOW()'),
	        	'updated_at' => \DB::raw('NOW()')
	        	],
	        	[
	        	'name'       => 'search',
	        	'model'      => 'users',
	        	'created_at' => \DB::raw('NOW()'),
	        	'updated_at' => \DB::raw('NOW()')
	        	],
	        	[
	        	'name'       => 'findby',
	        	'model'      => 'users',
	        	'created_at' => \DB::raw('NOW()'),
	        	'updated_at' => \DB::raw('NOW()')
	        	],
	        	[
	        	'name'       => 'first',
	        	'model'      => 'users',
	        	'created_at' => \DB::raw('NOW()'),
	        	'updated_at' => \DB::raw('NOW()')
	        	],
	        	[
	        	'name'       => 'paginate',
	        	'model'      => 'users',
	        	'created_at' => \DB::raw('NOW()'),
	        	'updated_at' => \DB::raw('NOW()')
	        	],
	        	[
	        	'name'       => 'paginateby',
	        	'model'      => 'users',
	        	'created_at' => \DB::raw('NOW()'),
	        	'updated_at' => \DB::raw('NOW()')
	        	],
	        	[
	        	'name'       => 'assigngroups',
	        	'model'      => 'users',
	        	'created_at' => \DB::raw('NOW()'),
	        	'updated_at' => \DB::raw('NOW()')
	        	],
	        	[
	        	'name'       => 'restore',
	        	'model'      => 'users',
	        	'created_at' => \DB::raw('NOW()'),
	        	'updated_at' => \DB::raw('NOW()')
	        	],
	        	[
	        	'name'       => 'deleted',
	        	'model'      => 'users',
	        	'created_at' => \DB::raw('NOW()'),
	        	'updated_at' => \DB::raw('NOW()')
	        	]
        	      ]
                    );
And if you want to assign these permissions to the admin group by default add this code

		$permissionIds = DB::table('permissions')->whereIn('model', ['users'])->select('id')->lists('id');
		$adminGroupId  = DB::table('groups')->where('name', 'Admin')->first()->id;
		foreach ($permissionIds as $permissionId) 
		{
			DB::table('groups_permissions')->insert(
				[
				'permission_id' => $permissionId,
				'group_id'      => $adminGroupId,
				'created_at'    => \DB::raw('NOW()'),
				'updated_at'    => \DB::raw('NOW()')
				]
			);
		}
Some times you create rest api that doesn't require permission to access or doesn't require the user to be logged in, you can achieve that by adding your api name to one of two arrays in the controllers:

    protected $skipPermissionCheck = [here goes the names of the apis that doesn't need permissions];
    protected $skipLoginCheck = [here goes the names of the apis that doesn't need login];
## Finally
### add the created module namespace to the getRepoNameSpace funtion in Core.php in Core module.