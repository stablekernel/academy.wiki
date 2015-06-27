TODO: Add info about installing default codestyle settings

##### Turn off file headers
Turn off file headers by clearing the content in the file header found here:
Preferences > Editor > File and Code Templates > Includes > File Header: [clear the file]

#### Casing
Type                 | Example
---                  | ---
Class Names          |`PascalCasedWords`
Constants            |`UNDERSCORES_BETWEEN_WORDS`
Instance variables   |`fieldName` [`this.fieldName` when ambiguous]  
Methods              |`methodName()`  
Local variables      |`localVariableName`  

#### Class File Ordering
0. interface declarations
0. public constants
0. private constants
0. instance variables
0. dependencies
0. data
0. override methods
0. public methods
0. private methods

#### Methods
```
public ReturnType methodName(ParameterType parameter) {
    return doSomething();
}
```

#### Properties
##### Setters
```
public void setProperty(PropertyType propertyValue) {
    this.propertyValue = propertyValue;
}
```

##### Getters
```
public PropertyType getProperty() {
    return property;
}
```

#### Whitespace

##### Linebreaks
Never more than one line break in a row.

##### Spacing
```
if (a + b == c) {
    callMethod();
1234
}
```

##### Braces
Opening brace on same line
Always use braces, including one line ifs
```
if (somethingIsTrue) {
    doSomethingElse();
}
```

##### Alignment
Align method calls when multi-line
```
setPointsChanges.debounce(2, TimeUnit.SECONDS)
                .flatMap(sp -> equipmentManager.setSetPoint(equipment, WH, sp))
                .compose(Rx.bind(this))
                .subscribe(this);
```

### Class Responsibilities w/in the Domain Model

##### Entities

Responsible for:
* modeling data and behavior for core domain concepts
* mapping to local persistence structures
* potentially mapping to remote data structures (if local model closely matches remote model)  

Used by:
* Fragments
* ViewModels
* Managers


##### Managers

Responsible for:
* coordinating backend related activities
* deciding between local or remote data access
* delegating to web service objects
* delegating to disk persistence objects
* housing domain logic that exists outside of a single domain entities

Used by:
* Fragments

##### WebServices

Responsible for: 
* remote persistent data storage
* remote procedure calls
* abstracting away HTTP details like:
 * urls
 * query params
 * base endpoints 
 * request/response body
* serializing/deserializing between entities and JSON/XML

Used by:
* Managers

##### Stores

Responsible for:
* local persistent disk storage
* serializing/deserializing between entities and disk
* optimizing for specific disk persistence implementation

Used by:
* Managers


#### Constants
type                    | example
---                     | ---
Fragment Arguments      |`ARGS_KEY_NAME`  
Intent Extras           |`EXTRA_KEY_NAME`  
onActivityResult Data  	|`DATA_KEY_NAME`  
Request Code 		|`REQUEST_CODE_NAME`  
Saved Instance State    |`SAVED_KEY_NAME`

#### Fragments

#####Overall
Have the Fragment Implement rx.Observer for the primary subscription of the fragment.  Usually the loading of the backing model object.
Order inside class file
0. TAG
0. public constants
0. private constants
0. @Injects
0. @InjectViews
0. private data fields
0. public static factories
0. Fragment lifecycle overrides in order they are called
0. Other @Overrides from implemented interfaces and annotation libs

##### Static Factory Methods
Static factory methods should be used to create Fragment instances so that the details of managing fragment arguments are encapsulated and reusable.

```
public static SpecificFragment newInstance(int argOne, String argTwo) {
    SpecificFragment fragment = new SpecificFragment();
    Bundle args = new Bundle();
    args.put(ARGS_FIRST, argOne);
    args.put(ARGS_SECOND, argTwo);
    fragment.setArguments(args);
    return fragment
}
```

##### Lifecycle Callback Responsibilities

###### onCreate()
* initialize instance variables  
* fragment arguments  
* data caches  
* adapters  
* handlers  
* set up fragment options  
* setHasOptionsMenu(true);  
* setRetainInstance(true);  

###### onCreateView()
* Inflate view
* Inject with ButterKnife
* Return view
* Update any view state from available model data
* Kick off async loading of data (RxJava subscription) that will eventually update the view state

###### onActivityCreated()
this is where you will work with views owned by the Activity (like a ActionBar)

###### onStart()
Set ActionBar/Toolbar title

##### Patterns [WIP]
##### updateModel(T instance)
Setter for the private entity field.  May be public or private depending on needs.
This will call onEntityTypeUpdated() at the end

###### onModelUpdated()
Handles refreshing the UI now that the backing data has changed
Called from:
updateModel(T)
Anywhere that the model object has changed at a per property level.  This usually happens when the UI needs to be updated before the full lifecycle of a web service call has completed
Don’t
Use setTargetFragment() to reference fragments in another level of the Fragment Manager heirarchy

##### Managers
Generally one per model object that maps to a Fragment
May not be true for composite type Fragments.  Example: reporting that aggregates different layers of the model tree
