## Custom Functions
Custom functions are compiled pieces of code that can be called at any time during the mission. Functions should be used if you need to run the same code (perhaps with some dynamic variables) multiple times.

### Adding a function
All ARCOMM functions should be kept in the folder `f\arc\`. In that folder you'll find a file called `config.hpp`. This is where you'll define your function. Inside the file you'll notice some classes separating different categories. You need to decide whether your function needs its own category or whether it can reside in an existing one. For this demonstration we'll add a new category.

Start off by defining the class like shown below. Note this **must** be inside the `ARC` class.
```c++
class markers
{

};
```

Inside your newly created class you need to define the path to the function files. Do this by adding the following line inside.
```cfg
file = "f\arc\markers";
```

Next you can add the function definition. The name of the function should describe what the function does. For this example we'll call it `addTrackingMarker`. Copy the line below into `class markers`.
```c++
class addTrackingMarker {};
```

Now you can create the function file. The file should reside in the same path you defined above, for example `f\arc\markers`. All function files need to be named specifically. Always start with `fn_` followed by your function name, for example `fn_addTrackingMarker.sqf`.

Inside your newly created file is where your function's code lives. For this example the function will simply create a marker on the given unit and then proceed to track the marker on the units position until the unit dies.
```

```

### Calling a function