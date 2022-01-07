# Overview
A method is a [[function]] that is part of a [[class]]. (In Java, most [[functions|Function]] are methods because the only way to create a [[function]] that isn't a member of a [[class]] is with a [[lambda]].) Methods can access [[member variables|Variable#Member variable]] as if they were in the local [[scope]], but they can also have [[local variables|Variable#Local variables]] and [[parameters|Variable#Parameters and arguments]]  with the same names as existing [[member variables|Variable#Member variable]]. When this happens, the [[local variable|Variable#Local variables]] will be used by default when using the shared name, but the [[member variable|Variable#Member variable]] is still accessible using the [[this]] [[keyword]].
```java
// Java
// This class has two methods that provide access to the private member variable "x". One lets callers
// change the value of x (this method is called a "setter" or "mutator") and one lets callers view the
// value of x (this is called a "getter" or "accessor").
public class MethodExample
{
    private int x = 0;

    // This method is part of the MethodExample class because it is inside of the class's definition,
    // and it sets the value of the x member variable
    public void setX(int x)
    {
        // Set the member variable x to the argument x
        this.x = x;
    }

    // This method outputs the current value of the member variable x
    public int getX()
    {
        // We don't need to use the this keyword here because the only x in scope is the member variable
        return x;
    }
}
```

# Method calls
Methods that aren't [[static|Scope#Static]] have to be [[called|Function call]] from the [[scope]] of an [[object]] that contains the method, and may only be called from [[scopes|Scope]] that are appropriate for the method's [[access modifier]]. This means that methods can always be [[called|Function call]] from inside non-[[static|Scope#Static]] parts of their own [[class definition|Class#Definition]].
```java
// Java
public class MethodScopeExample
{
    public void methodA()
    {
        System.out.println("a");
        // methodB() is private, but methodA() is in the same class, so we can call methodB() from methodA()
        methodB();
    }

    private void methodB()
    {
        System.out.println("b");
    }
}

// This is illegal because methodA() must be called on an object
methodA();

// Create a MethodScopeExample object and call methodA() on it
MethodScopeExample example = new MethodScopeExample();
example.methodA();

// This is illegal because, although we have a MethodScopeExample object, methodB() is private
example.methodB();
```

# Further reading
[Defining Methods (Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/javaOO/methods.html)