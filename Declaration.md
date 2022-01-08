# Overview
Declaration is how programmers state that things exist in their programs. They tell the [[compiler]] how data should be organized in [[memory]] and provide programmers with a record of the resources at their disposal. [[Variables|Variable]], [[functions|Function]], and [[classes|Class]] all need to be declared before they can be used, and they only exist in the same [[scope]] as they were declared in. Declaration only makes something exist; for it to have any meaning (i.e. a value), it must be [[defined|Definition]]. In Java, classes and (non-[[abstract]]) functions must always be [[defined|Definition]] immediately after they are declared, but this isn't required in C++. A declaration that isn't immediately followed by a [[definition]] is called a "forward declaration."

# Variables
When declaring a variable, the programmer needs to provide a [[type]] followed by a name.
```c++
// C++
// Declares a variable called "foo", which can hold an integer.
int foo;

// Declares a variable called "bar", which can hold a pointer to an instance of the class ExampleClass.
ExampleClass* bar;
```

# Functions
Function declarations must provide what is called a "function prototype" (you may also hear "function signature" or "function interface"). A function prototype has all the information necessary to [[call a function|Function Call]]: the function's name, its inputs (also called "arguments" or "parameters"), and the type of its output (its "[[return]] type"), but no information about how the function works.
```c++
// C++
// Declares a function named "func" which takes a floating point number called "f" and a pointer to an ExampleClass
// called "example" as inputs, and returns a boolean as an output.
bool func(float f, ExampleClass* example);
```

# Classes
A class declaration simply states that there is a class with a certain name without saying anything about its composition. This doesn't allow the class to be used on its own, so class declarations are often done at the same time as class definitions for convenience. However, class declarations without definitions are frequently used in [[header files|Header File]] to reduce the number of [[dependencies||Include]] they have; this is called "forward declaring" the class. 
```c++
// C++
// Declares a class named ExampleClass
class ExampleClass;
```

# Further reading
[Declaration (computer programming) (Wikipedia)](https://en.wikipedia.org/wiki/Declaration_(computer_programming))