# Overview
[[Functions|function]] are used by calling them, which causes the code in their [[body|Function#Body]] to run. The [[function's signature|Function#Signature]] describes a "contract" of sorts for calling the function by describing the [[function]]'s inputs ([[parameters|Variable#Parameters and arguments]]) and output ([[return type|Return]]). A [[function]] can be called using its name, followed by a comma-separated list of [[arguments|Variable#Parameters and arguments]] in parentheses which match the [[parameters|Variable#Parameters and arguments]] specified by the [[function signature|Function#Signature]]. The [[arguments|Variable#Parameters and arguments]] passed to a [[function]] are inputs that can tell the [[function]] how to behave. If the [[function]] has a [[return type|Function#Signature]] that isn't `void`, then the function call's value will be whatever the [[function]] [[returns|Return]] when the call finishes. The code that calls a [[function]] is referred to as the [[function]]'s "caller."

```Java
// Java
// This declares a function called "isGreaterThan5" which takes one floating-point number as a parameter, and
// defines it with the proceeding body block
boolean isGreaterThan5(float num)
{
    if(num > 5)
    {
        // This is a call to the println() function inside of System.out, which we are passing the argument "Yes!"
        System.out.println("Yes!");
        return true;
    }
    else
    {
        // This is another call to the println() function inside of System.out, which we are passing the argument "No!"
        System.out.println("No!");
        return false;
    }
}

// Below are several examples of calls to isGreaterThan5().

// This makes the above isGreaterThan5() function run with the "num" parameter set to 1. The function will return false
// in this case, so the function call's value will be false and the "answer" variable will be set to false in turn.
boolean answer = isGreaterThan5(1);
// This makes the function run again with the "num" parameter set to 6, causing the function to return true instead
answer = isGreaterThan5(6);
// These will cause compile errors because isGreaterThan5() can only take one argument of type float
answer = isGreaterThan5("2");
answer = isGreaterThan5();
answer = isGreaterThan5(1, 2);
// This will cause a compile error because isGreaterThan5() only returns booleans
int x = isGreaterThan5(4);
```