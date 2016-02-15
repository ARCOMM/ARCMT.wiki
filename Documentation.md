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
```sqf
// If this isn't being executed on the server, exit script
if (!isServer) exitWith {};

private ["_unit","_delay"];

_unit = _this select 0;
_delay = _this select 1;

// Create the marker
_markerName = format ["TrackingMarker_%1", name _unit];
_marker = createMarker [_markerName, (getPos _unit)];
_marker setMarkerShape "ICON";
_marker setMarkerType "mil_dot";
_marker setMarkerColor "ColorRed";

// Execute this code in a scheduled environment
[_unit, _delay, _markerName] spawn {
	// Every X seconds update the marker position if the unit is alive
	while {alive (_this select 0)} do {
		(_this select 2) setMarkerPos (getPos (_this select 0));
		sleep (_this select 1);
	};
	
	// Unit died, delete the marker
	deleteMarker (_this select 2);
};

// Return the marker name
_markerName
```

### Calling a function
To call the function we created above simply execute to following line of code. This can be placed in the `init.sqf` or be called during the mission. Parameters are passed in via the array at the start. Our function requires a unit object and a delay in seconds.
```sqf
_markerName = [MyUnitName, 60] call ARC_fnc_addTrackingMarker;
```

### Contributing a Function
If you want your function to be added to the framework simply fork this repository and submit a pull request. There are plenty of Git/GitHub guides out there to get you started.