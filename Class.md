# Overview
A class is custom [[data type|Type]] that programmers can create and use in their programs. Classes are made up of state information (as [[member variables|Variable#Member variables]]) and behaviors (as [[methods|Function]]). A class is a [[generalized way of describing|Abstraction]] a certain kind of thing, and the actual things that classes describe are called [[objects|Object]]. As an example, `Person` could be a class that describes what people are in terms of their states and behaviors, and you--as an individual--would be an [[object]] of the `Person` [[type]]. We use classes when we need to combine multiple pieces of information of different [[types|Type]] into a single entity.

# Definition
A class is defined using a [[block]], similar to a [[function]]; everything inside of the [[block]] is part of the class definition.

```java
// Java
// Declare a publicly-available class called Example with the proceeding definition
public class Example
{
    // Each object of the Example type has its own integer called x, which starts with the value 1. It is private,
    // so it can't be accessed outside of the Example class.
    private int x = 1;

    // New Example objects can be created by calling this constructor, which takes an integer also called x
    public Example(int x)
    {
        // Inside of Example's methods, we can use the "this" keyword to access members and methods that this object has.
        // This statement sets the "x" that we declared in the class definition to the "x" parameter to this constructor.
        this.x = x;
    }

    // This method returns the value of the "x" member variable so that code outside of Example can get
    // that information
    public int getX()
    {
        // Unlike in the constructor, there's only one "x" in this scope, so we don't need to use "this"
        return x;
    }
}
```

# Further reading
[What Is A Class? (Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/concepts/class.html)