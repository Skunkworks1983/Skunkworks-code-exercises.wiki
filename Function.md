# Overview
A function is a way to reuse or generalize a set of instructions; it's a way to run the same piece of code in multiple places without rewriting it over and over. It can take a number of inputs, perform some operations, and [[return]] an output. A function can be run by [[calling|Function Call]] it. A function has two main parts:
* function signature (also called a "function prototype" or "function interface"): this contains all of the information you need to correctly call the function, and is set by the programmer at [[declaration]]
* function body: this contains the code that is run when the function is called, and is set by the programmer at [[definition]]

A function that is part of a [[class]] is called a [[method]].

# Signature
The signature is like a contract that explains to callers what to expect when [[calling the function|Function call]]. The signature is made up of three parts:
* name (or "identifier"): a way to refer to the function; set at [[declaration]] and used when [[defining|Definition#Function]] and [[calling the function|Function call]]
* [[return]] [[type]]: the [[data type|Type]] of the values that the function can [[output|Return]]
* parameter list (or "argument list"): the list of inputs taken by the function

A function's parameters are [[variables|Variable]] that only exist within the function. The parameter list in the function signature acts as their [[declaration]], and they are [[defined|Definition]] when the function is [[called|Function call]]. Technically speaking, "argument" refers to a value passed to a function (i.e. given as input during a [[call|Function call]]) and "parameter" refers to a variable declared in the function signature that contains an argument, but the terms are often used interchangeably.
```c++
// C++
// Function signatures have the following format: returrntype name(parametertype parametername, ...);
// This function returns booleans, is named "isGreaterThan5", and takes a floating point number
// as an argument through the parameter "num"
bool isGreaterThan5(float num);

// This function returns nothing, is called "doSomething", and takes no inputs
void doSomething();

// This function returns an integer, is called "add", and takes two integers as inputs
int add(int x, int y);
```

# Body
The body contains the behavior of the function. The function's body is enclosed in a [[block]] and has all of the code that will run when the function is [[called|Function call]]. The function's [[arguments|Variable#Parameters and arguments]] can be accessed by the names defined in the signature within the body of the function, but these names [[stop existing once the function ends|Scope]]. If a function's signature specifies a [[return]] [[type]] that isn't void, the function must [[return]] a piece of data that fits the [[return]] [[type]] no matter what.
```c++
// C++
// This function checks if a floating point number is greater than 5, then returns true or false indicating whether
// or not it is after printing the answer to the screen.
// Note that no matter what num's value is, the function will return something.
bool isGreaterThan5(float num) // This is the signature again so the compiler knows which function we're defining
{ // The part in here is the body
    if(num > 5) // This is the num from the signature, whose value will be set each time the function is called
    {
        printf("Yes!");
        return true;
    }
    else
    {
        printf("No!");
        return false;
    }
    // If we tried to return something besides true or false here, the compiler would give us an error
    // because anything that isn't true or false can't have the "bool" type used in the signature
}

// This function will cause a compiler error because it has a return type in its signature but doesn't
// return anything in the body
int add(int x, int y)
{
    x + y; // This doesn't do anything because we don't use the result
}
```

# Further reading
[Functions (Cplusplus.com)](http://www.cplusplus.com/doc/tutorial/functions/)