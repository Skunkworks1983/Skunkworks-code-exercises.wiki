# Overview
An object is a single instance of a [[class]]. A class is a [[data type|Type]], and an object is a single piece of data of that type. Objects are created using the [[new]] [[keyword]], and [[variables|variable]] can store objects if their [[data types|Type]] match. Objects contain all of the [[member variables|Variable#Member variables]] and [[methods|Method]] that their [[class definition|Class#Definition]] says, and the [[public|Access modifier]] ones can be accessed by using the dot [[operator]] (`.`) on the object.

```java
// Java
// Declare a publicly-available class called Example with the proceeding definition (see the Class page for details)
public class Example
{
    private int x = 1;

    public Example(int x)
    {
        this.x = x;
    }

    public int getX()
    {
        return x;
    }
}

// Create a new instance of Example, with x set to 2, and store it in the "exampleObject" variable
Example exampleObject = new Example(2);
// Call the getX() method on exampleObject, which will return 2
int exampleObjectX = exampleObject.getX();
// This will cause a compile error because the x member variable in Example is private
exampleObjectX = exampleObject.x;
```

# Further reading
[What Is an Object? (Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/concepts/object.html)