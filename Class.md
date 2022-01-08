# Overview
A class is custom [[data type|Type]] that programmers can create and use in their programs. Classes are made up of state information (as [[member variables|Variable#Member variables]]) and behaviors (as [[methods|Method]]). A class is a [[generalized way of describing|Abstraction]] a certain kind of thing, and the actual things that classes describe are called [[objects|Object]]. As an example, `Person` could be a class that describes what people are in terms of their states and behaviors, and you--as an individual--would be an [[object]] of the `Person` [[type]]. We use classes when we need to combine multiple pieces of information of different [[types|Type]] into a single entity and do some [[self-contained work|Abstraction]] with that information. In Java, all code has to be inside of a class definition except for [[package]] statements, [[import]] statements, and class definitions themselves.

# Definition
A class is defined using a [[block]], similar to a [[function]]; everything inside of the [[block]] is part of the class definition. In Java, all [[methods|Method]] declared in the class definition must also have their definitions attached, unless they are [[abstract]].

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

# Constructors
A constructor is a special type of [[method]] that creates an instance of its class (i.e. an [[object]] of the class's [[type]]). In Java, constructors must be called with the [[new]] [[keyword]] and can't be called on [[objects|Object]] like other [[methods|Method]]. Constructors always have the same name as their class. Their [[declarations|Declaration#Functions]] don't include [[return types|Return]] and their [[bodies|Function#Body]] don't include [[return]] statements because they always [[return]] an object of their own [[type]]. A constructor that takes no [[parameters|Variable#Parameters and arguments]] is called a "default constructor;" every class that doesn't [[define|Definition]] any constructors will implicitly have a default constructor.

```java
// Java
public class ConstructorExample
{
    // Declarations and definitions at the class level (like these) will happen whenever any constructor
    // is called
    private int x = 1;
    private int y;

    // This is the default constructor for the ConstructorExample class. Calling it will create a new
    // ConstructorExample object.
    public ConstructorExample()
    {
        // x is set when it's declared above, so we only need to set y in here
        this.y = 0;
    }
    
    // This constructor takes two parameters, so it isn't the default constructor
    public ConstructorExample(int x, int y)
    {
        this.x = x;
        this.y = y;
    }
}

// Create some new ConstructorExample objects and store them in variables
ConstructorExample example = new ConstructorExample(); // This calls the default constructor
ConstructorExample example2 = new ConstructorExample(3, 4); // This calls the other constructor
// These are illegal because constructors are accessed differently from other methods
example.ConstructorExample(); // Can't call a constructor on an object
example = ConstructorExample(); // Have to use the new keyword
ConstructorExample.ConstructorExample(); // Constructors aren't static
```
```java
// Java
public class DefaultConstructorExample
{
    public int x = 1;
}
// Even though DefaultConstructorExample doesn't define a constructor of its own, the default
// constructor for it still exists
DefaultConstructorExample example = new DefaultConstructorExample();
System.out.println(example.x); // This will print "1"
```

# Further reading
[What Is a Class? (Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/concepts/class.html)