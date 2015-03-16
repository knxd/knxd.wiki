In order to clean up this code base, one should employ the following conventions when contributing to this project. Note that, this list is incomplete in it's current form. I urge you to evaluate and extend these guidelines.

### Header units
Files containing header units should carry a file extension `.h`. 

You must use a header guard in the form of `KNXD_PATH_TO_FILE_H_` (e.g. `KNXD_LIBSERVER_EIBNETIP_H_`) to prevent collisions when including files twice.

You may
  - define type aliases,
  - define data structures,
  - declare methods and non-static functions,
  - define inlinable methods and functions,
  - define template methods and functions

You must not
  - resolve namespaces (e.g. `using namespace xyz`),
  - define non-inlinable methods and functions,
  - define static functions

### Include statements
There are two types of `#include` directives.
Use `#include <...>` to include a global header unit (e.g. standard library or external dependency).
In order to include header units which are part of this project, you must use the form `#include "..."` where `...` represents the path relative to the including file.

### Docstrings
Use docstrings to document features. Simply prepend a docstring comment to the declaration of your function, method or data type. If your feature consists of a definition only, you may also attach it to the definition.

Example with functions:
```c++
/**
 * My function does X with the parameters 'param1' and 'param2'
 * to achieve Y.
 */
int my_function(int param1, int param2);
```

Example with data types:
```c++
/**
 * A short description of 'MyStruct'
 */
class MyStruct {
public:
	/**
	 * Describe 'some_field1' here
	 */
	int some_field1;

	/**
	 * Describe what 'perform(int)' does here
	 */
	void perform(int x);
};
```