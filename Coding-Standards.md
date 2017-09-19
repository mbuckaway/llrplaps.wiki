The llrplaps project is designed to be a well written and well behaved application. To this end, we'd like to institute a few rules for working on the code:

* All classes are defined in a header file and a separate class file is use for implementation
* Unless required for performance, inline method shall be no longer than three lines. Longer methods shall be defined in the class implementation and not definition.
* All classes must be in a namespace and never appear in the root namespace unless absolutely necessary. The selected top level namespace is LLRPLaps.
* While these is a QT application, use of std lib methods, templates, and classes is preferred over QT classes
* Classes shall only derive from QObject when QT functionality is required
* Signals and slots are to be used UI code and sparingly where required in other code.
* Allocating memory on the stack is preferred for small objects, and the use of std::shared_ptr is required for all objects allocating memory in the heap.
* The use of GOTO it strictly forbidden. Use proper exception handling.
* All private and protected class variables will be proceeded with the "_" (underscore) character, and getters and settings used to access them outside the class.
* All private methods will start with a lowercase character and use camel case for the function name. The exception is getters/setters which will always start with a lowercase "get" or "set" followed by the camel case variable name.
* Public methods will start with an uppercase character and use camel case to define the name. 
* Method and variable names will be descriptive of their function.
* The use of type prefixes for variables shall not be used.
* The type of "auto" is preferred to defining a new variable such that the variable shall always be defined with a value.
* Variable names will be camel case and not use underscores in their names
* Code will be indented with 4 spaces and not tabs. The default CLion properties in git are set for this setting.
* Braces follow on the next line for method names, for, while, etc. type statements.
* All exceptions shall be thrown by reference (no pointers!), and be caught by const reference (ie. const std::exception& e)
* All exceptions are to have a base case of std::exception at the top level to eliminate the need for catching undefined exceptions (catch (..)).
* Passing parameters to a method by const reference is preferred over pass by value or pass by pointer.
* Use of pointers is to be kept to a minimum as references are preferred.


