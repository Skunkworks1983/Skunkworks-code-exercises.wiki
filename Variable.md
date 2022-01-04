# Overview
A variable is a container for data that exists in [[memory]]. It allows a program to store information for later user. Variables have four qualities:
 * name (or "identifier"): a label used to refer to the variable
 * [[type]]: a description of what kind of data can be contained by the variable
 * [[address|Pointer]]: the variable's location in [[memory]]
 * value: the data that the variable contains

Name and type are set by the programmer, and address is set by the compiler, at [[declaration]]; value is set by the programmer at [[definition]].

# Types
There are a few different kinds of variables; all of them have the same four qualities listed above, but they're used in different contexts.

## Local variables
Local variables are created in the [[scope]] of a [[function]]. They are used to temporarily store information during the course of a [[function call]]. They only exist inside the function they are [[declared|Declaration]] in.
```java
// Java/C++
void doNothing()
{
    // x is a local variable in the function doNothing() (it can also be said that x is "local to" doNothing())
    int x = 1;
}
```

## Member variables
Member variables are created in the [[scope]] of a [[class]]. They allow all [[objects|Object]] that are instances of the [[class]] to store the same types of information, organized in the same way. Member variables have the same names and [[data types|Type]] in every instance of a [[class]], but they have different [[addresses|Pointer]] and values. However, member variables can also be [[declared|Declaration]] as [[static|Scope#Static]], which makes them belong to the [[class]] instead of to [[objects|Object]]; this means that there is only one [[address|Pointer]] and value for a static member variable in the whole program.

```java
// Java/C++
class MemberExample
{
    // this declares a static member variable called "staticVariable" that can hold integers, and defines its initial value as 1
    private static int staticVariable = 1;
    
    // this declares a member variable called "memberVariable" that can hold decimal numbers in the "double" format, and defines its initial value as 2
    private double memberVariable = 2.0;

    public double getMemberVariable()
    {
         // inside of a class, member variables can be accessed through the "this" keyword
         return this.memberVariable;
    }

    public int getStaticVariable()
    {
        // static member variables belong to the class, not the object, so "this" doesn't work
        return MemberExample.staticVariable;
    }
}
```

## Parameters and arguments
A parameter is a variable that is created during [[declaration]] of a [[function]], and it represents an input to that [[function]]. An argument is a value passed to the [[function]] that defines the parameter during a [[function call]]. Parameters are used to make small changes to what the [[function]] does so that it can be used in different ways.

```java
// Java
// the printSum() function below has two integer parameters, x and y
void printSum(int x, int y)
{
    System.out.printf("the sum is %d", x + y);
}

// calling printSum() with the arguments 1 and 2 will cause printSum() to run with x set to 1 and y set to 2,
// which will cause the program to print "the sum is 3"
printSum(1, 2);
```

# Uses
Variables can stand in for [[literal]] values of the same type:
```java
// Java
String message = "this is some text to print";
System.out.println(message);

int x = 1;
int y = x + 1;
```
Variables' values can also change, which makes it so the same line of code can do different things. More broadly, this means that we can write code that [[can solve lots of similar problems|Abstraction]] instead of just one specific problem. We can write code to handle the general version of the problem and substitute variables for specific details.

# Further reading
[Variables (Cplusplus.com)](http://www.cplusplus.com/doc/tutorial/variables/)

[Variables (Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/variables.html)