# Overview
Definition is when user-created things are given values by the programmer. Anything that is [[declared|Declaration]] must be defined before it can be [[evaluated|Evaluation]] (although it is possible to combine a declaration and a definition into a single statement).

# Variables
[[Variables|Variable]] are defined by assigning a value of the correct [[type]] to them; this is most often done using the assignment-equals ("=") operator. The first time this is done for a certain variable is called the "initialization" of the variable. When a variable is assigned a value, it stores the given value at its [[address|Pointer]] in [[memory]]. The variable will evaluate to its assigned value until its assigned value changes or it stops existing (i.e. goes out of [[scope]]).

```c++
// C++/Java
// This declares an integer called "a", then defines it as 1. "a" can only be defined after it is declared.
int a; 
a = 1;

// This does the same thing, but combines the declaration and definition into one line.
// If you tried to use this code as written, you would get a compile error here because
// "a" has already been declared.
int a = 1; // This is the initialization of a

a = 2; // This is a definition of, or assignment to, a; this is not the initialization of a
a = false; // This doesn't work because a is an int, not a bool
a = add(1, 2); // If add() is a function that adds two integers together, a will have the value 3
```

# Functions
[[Functions|Function]] are defined by giving them a body. The body needs to be preceded by the function prototype for the [[compiler]] to know which function is being defined. A function must be defined in order to be [[called|Function Call]], but only the declaration needs to happen chronologically before any [[calls|Function call]].

```c++
// C++/Java
// This declares a function called "add", then defines it.
int add(int x, int y); // This is a declaration

int add(int x, int y) // This is a definition, although if add() hadn't already been declared,
{                     // it would also be a declaration
    return x + y;
}
```

# Classes
[[Classes|Class]] are defined by declaring all of their [[member variables|Variable#Member variables]] and [[methods|Method]] inside of a [[block]]. A class definition says what data all instances of the class have. In C++, [[class definitions|Class#Definition]] don't necessarily need to define all [[members|Variable#Member variable]] and [[methods|Method]], but they can, and the [[members|Variable#Member variables]] and [[methods|Method]] must be defined [[at some point|Source File]]. In Java, [[class definitions|Class#Definition]] must contain [[declarations|Declaration]] of all [[member variables|Variable#Member variables]] and definitions of all [[methods|Method]].

```c++
// C++
// This defines a class called "ExampleClass", which contains an integer called "a", a constructor,
// and a method called "add".
// Note that the member variable a, the constructor, and add() are not defined here, only declared.
// The lack of method definitions is what makes this class definition invalid in Java.
class ExampleClass
{
    int a;
    
    ExampleClass(int a);
    int add(int x);
};
```

# Further reading
[What is the difference between a declaration and a definition? (Stack Overflow)](http://stackoverflow.com/questions/1410563/what-is-the-difference-between-a-definition-and-a-declaration)

[Declarations and Definitions (Microsoft C++ Language Reference)](https://msdn.microsoft.com/en-us/library/0e5kx78b.aspx)