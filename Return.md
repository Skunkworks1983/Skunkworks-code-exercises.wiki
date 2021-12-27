# Overview
Return statements are [[control flow]] statements used to end [[function calls|Function call]] and output values. Return statements can be used in any [[function]] to immediately stop the [[function]] and go back to the [[caller|Function call]], and [[functions|Function]] that don't have `void` as their [[return type|Function#Signature]] can include a value in a return statement to have it passed back to the [[caller|Function call]]. Because return statements immediately end the [[function]] that they are in, a [[function call]] can only output one thing. When a [[function call]] is evaluated, its value is the value given to the return statement, which is called the "return value." The return value's [[type]] must match the [[return type|Function#Signature]] of the [[function]].
```java
// Java
// This function can be used to make sure that a number is within a certain range
double clampNumber(double number, double minimum, double maximum)
{
    if(number < minimum)
    {
        // If the number is below the minimum, then the function stops and outputs the minimum value
        return minimum;
    }
    // We don't need to use an else here because the above return statement makes the function end if 
    // that if statement's condition is true, so we can only reach this if statement if the above one's
    // condition is false
    if(maximum < number)
    {
        // If the number is above the maximum, then the function stops and outputs the maximum value
        return maximum;
    }
    // We don't need to check anything here because the return statements guarantee that the only way
    // to get here is if the previous conditions were false
    return number;

    // This line will never be run because it's after a return statement
    System.out.println("impossible");
}

// result will be 0 because in clampNumber(), number is between minimum and maximum, so number will be
// the return value
double result = clampNumber(0, -1, 1);

// This function prints something if skipPrinting is false, or does nothing if skipPrinting is true
void doNothing(boolean skipPrinting)
{
    if(skipPrinting)
    {
        // doNothing() returns void, so we can't give anything to this return statement, but it still
        // ends the function
        return;
    }
    // if skipPrinting is true, then the above return statement ends the function before this line runs
    System.out.println("nothing accomplished");
}
```
If a function does not have the void [[return type|Function#Signature]], then the function must end by returning a value of the right [[type]] no matter what. 
```java
// Java/C++
// This function will cause a compile error because it doesn't always return something
int add(int x, int y)
{
    if(x + y > 10)
    {
        return x + y;
    }
    // The only return statement is inside an if statement, so if the condition in the if statement
    // is false, then there's a way the function can reach the end without hitting a return statement.
    // Because add() says that it returns an int in its signature, this is illegal.
}
```

# Further reading
[Returning a Value from a Method (Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/javaOO/returnvalue.html)