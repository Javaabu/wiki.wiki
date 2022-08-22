This details the steps to build a project after generating a Javaabu skeleton. These notes kickstarted with the SPINS project.

Follow these steps for each module in the system.

## 1. Create Migration (tables)

- *php artisan make:migration create_users_table* (keep the name of the table plural, like users or venues etc.)

* after making the table columns, run *php artisan migrate*

> **::Side Notes::**
>
> *About foreign key:*
>
> ```php
> $table->foriegnId('criteria_id')->constrained()->cascadeOnDelete();
> ```
>
> foreignId()->constrained() - whats that?
>
> **-- used to be --**
>
> ```php
> Schema::table('posts', function (Blueprint $table) {
> 	$table->unsignedBigInteger('user_id');
> 	$table->foreign('user_id')->references('id')->on('users');
> });
> ```
>
> **-- now --** 
>
> ```php
> Schema::table('posts', function (Blueprint $table) {
> $table->foreignId('user_id')->constrained();
> });
> ```
>
> The foreignId method creates an UNSIGNED BIGINT equivalent column, while the constrained method will use conventions to determine the table and column name being referenced. If your table name does not match Laravel's conventions, you may specify the table name by passing it as an argument to the constrained method:
>
> https://laravel.com/docs/8.x/migrations#foreign-key-constraints

  

## 2. Create Model

- *php artisan make:model Venue* - (singular is convention)

- add fillable fields - tells which fields the end-user can fill or send in the request that the app will accept

  

## 3. Create Validation Class

- *php artisan make:request VenuesRequest* - (CamelCase) (make one class for all requests validation with if conditions in the class to target each route methods)

```php
public function rules()
    {
        $rules = [
          'name' => 'string|max:255',
          'description' => 'string|max:255',
          'lat' => 'latitude|required_with:lng',
          'lng' => 'longitude|required_with:lat',
        ];

        if ($venue = $this->route('venue')) {
            //
        } else {
            $rules['name'] .= '|required';
            $rules['description'] .= '|required';
            $rules['lat'] .= '|required';
            $rules['lng'] .= '|required';
        }

        return $rules;
    }

// https://laravel.com/docs/8.x/validation#available-validation-rules - check link to see available validation rules (eg: 'string|max|exists|' etc.)


```

> https://laravel.com/docs/8.x/validation#available-validation-rules

- the $this->route('city') checks if there is a named route parameter (basically means if the city exists, the url would be website/city/{city} the one in the {} is the route parameter), so the if condition checks whether the request is an edit or not, if not edit then the specified fields are required. (refer to RESTful routing)

lat and lng are not assigned as directly fillable in the model. Because we use Point type, we use package to convert lat long values to point type so we copied the HasCoordinate class to traits folder in the app and declared the model uses the trait (trait is basically copy pasting functionality into the project, this class basically acts like a middleman to the spatialtrait in the grimzy package). The model uses the trait so an instance of the model can use it to set coordinates in point way using lat and long. 

```php
$venue->setCoordinates($request->input('lat'), $request->input('lng'));
```



## 4.  Controller

- Add index method
- Add create method
- Add store method
- Add show method
- Add edit method
- Add update method
- Add destroy method

```php
public function index(Request $request)
    {
        $venues = Venue::all();
        return view('admin.venues.index', compact('venues'));
    }

    public function create(Request $request)
    {
        return view('admin.venues.create');
    }

    public function store(VenuesRequest $request): RedirectResponse
    {
        $venue = new Venue($request->all());
        $venue->setCoordinates($request->input('lat'), $request->input('lng'));

        $venue->save();
        $this->flashSuccessMessage();
        return redirect()->to(route('admin.venues.edit', $venue));
    }

    public function show(Venue $venue)
    {
        return view('admin.venues.show', compact('venue'));
    }

    public function edit(Venue $venue)
    {
        return view('admin.venues.edit', compact('venue'));
    }

    public function update(VenuesRequest $request, Venue $venue): RedirectResponse
    {
        $venue->fill($request->all());
        $venue->setCoordinates($request->input('lat'), $request->input('lng'));
        $venue->save();

        $this->flashSuccessMessage();

        return redirect()->route('admin.venues.edit', $venue);
    }

    public function destroy(Venue $venue)
    {
        $venue->delete();
        $this->flashSuccessMessage();

        return redirect()->route('admin.venues.index');
    }
```

// TODO: add trash, force-delete, bulk, restore

**// TODO: ADD RESTFUL ROUTING NOTES**



## How to add a crud module to the admin system using Generator

use the inhouse built generator 

1. php artisan generators:install position -f -s (if more than one word then use snake_case)

2. check migrations - add required new fields (create_positions_table.php)

3. check factory (PositionFactory.php) - if has a slug, then add HasSlug trait in the model

   - **Factory Faker**

     ```php
     public function definition()
        {
            return [
                'name' => $this->faker->words(3, true),
                'description' => $this->faker->optional(0.5)->sentence,
                'code' => $this->faker->words(3, true),
           ];
       }
     ```

     

4. check permissions seeder (PermissionsSeeder.php)

5. check roles seeder (RolesSeeder.php)

6. check model policy (eg: PositionPolicy.php)

7. check model. (eg: Position.php) - fillable fields, put use HasSlug, 

   If foreign key add:

    

   ```php
   //Member.php
   public function memberType(): BelongsTo
       {
           return $this->belongsTo(MemberType::class);
       }
   
   //MemberType.php
   public function members(): HasMany
       {
           return $this->hasMany(Member::class);
       }
   
   ```

   

8. check validation class (eg: PositionsRequest.php)

9. check controller (eg: PositionsController.php) - check store and update methods to see if there is extra things to do to the data received from request, ALSO ADD FOREIGN KEY ASSOCIATIONS IN THE METHODS THAT REQUIRE IT

   ```php
   $education->qualification()->associate($request->qualification_level)
   ```

   

10. check route file (eg: admin.php)

11. check sidebar (sidebar.blade.php) - manually add into menu_items array - check material admin for icons

12. check views (there will be folder for the model) 

    1. add auto slug part to _form.blade.php if necessary (replace the object in snake_case in singular) 

       - ```php
         <script type="text/javascript">
                 $(document).ready(function() {
                     //slugify
                     $("#slug").keypress(function (e) {
                         return restrictCharacters($(this), e, /[A-Za-z0-9-]/g);
                     });
         
                     @empty($venue)
                     $('#name').keyup(function () {
                         var str = $(this).val();
                         $('#slug').val(slugify(str, '-'));
                     });
                     @endempty
                 });
             </script>
         ```

    2. add fields to the list view table 

    3. add form group fields to the _form.blade.php 

       - ```php
         <div class="row">
                     <div class="col-md-8">
                         <div class="form-group">
                             {!! Form::label('name', ('Name').' *') !!}
                             {!! Form::text('name', old('name'), ['class' => add_error_class($errors->has('name')), 'placeholder' => ('Name'), 'required' => true]) !!}
                             @include('errors._list', ['error' => $errors->get('name')])
                             <i class="form-groupbar"></i>
                         </div>
                     </div>
                     <div class="col-md-4">
                         <div class="form-group">
                             {!! Form::label('slug', ('Slug').' *') !!}
                             {!! Form::text('slug', old('slug'), ['class' => add_error_class($errors->has('slug')), 'placeholder' => ('Slug'), 'required' => true]) !!}
                             @include('errors._list', ['error' => $errors->get('slug')])
                             <i class="form-groupbar"></i>
                         </div>
                     </div>
         
                 </div>
         
                 <div class="form-group">
                     {!! Form::label('description', ('Description')) !!}
                     {!! Form::textarea('description', old('description'), [
                             'class' => add_error_class($errors->has('description')). ' auto-size',
                             'placeholder' => ('Description'),
                             'rows' => 3
                     ]) !!}
                     @include('errors._list', ['error' => $errors->get('description')])
                     <i class="form-group__bar"></i>
                 </div>
         ```

    4. change in _table.blade.php in the rows slot (from 1 : 2 to 2 : 3)

       - ```php
         <tr>
         	<td colspan="{{ ! empty($no_checkbox) ? 2 : 3 }}">{{ __('No matching player levels found.') }}</td>
         </tr>
         ```

         

## Add Foreign Key

- nullondelete = Venue(ForeignID) deleted but event stays 

- cascadeOnDelete=  Venue(ForeignID)  delete everything deletes

```php
$table->foreignId('venue_id')->constrained()->nullOnDelete();
```