# Overview
A scope is a set of things in a program that exist in the same place at the same time. As code runs, data is created and stored in [[memory]], but not all of it needs to last forever or always be accessible. Using scopes lets the program forget--temporarily or permanently--about data that isn't relevant at the moment, which is useful for programmers because it [[reduces the amount of things we have to keep track of|Abstraction]] when we're writing code. If something exists and is accessible in a certain part of a program, then it's described as being "in-scope." If it doesn't exist or isn't accessible currently, but it was before or it will be later, it's "out-of-scope."

# Blocks
Each [[block]] has its own scope. Things that are declared within a [[block]] exist inside of that [[block]], but not outside. This includes in any nested [[blocks|Block]] as well.
```java
// Java
{
    // x will exist as long as the outer-most block here does
    int x = 1;
    {
        // x is accessible inside of this block as well because this is inside of the block that x was declared in
        int y = x + 1;
    }
    // y no longer exists here because the block it was declared in ended, so y went out of scope. This makes the
    // next line illegal.
    x = y;

    // Because the previous y no longer exists, we can declare another y that's unrelated to the first
    String y = "the old y is gone";

    // We can also declare a variable in one scope and then define it in a deeper scope
    int z;
    if(x == 1)
    {
        z = 2;
    }
    else
    {
        z = 3;
    }
}
// Now, none of the three variables exist anymore
```
Most things that use [[blocks|Block]] will follow these rules, including [[control flow]] statements and [[functions|Function]]. Scopes inside of blocks are referred to as "local," and things belonging to a local scope are said to be "local to" it.

# Classes
Most [[class declarations|Declaration#Class]] don't happen inside of a block, so these [[classes|Class]] exist in the "global" scope, which everything else in the program is inside of. Creating an [[object]] also creates a new scope where the [[member variables|Variable#Member variables]] and [[methods|Method]] from the [[object's|Object]] [[class]] exist, and this scope is tied to the [[object]].
```java
// Java
// The following two classes have a variable and a method with the same names, which is allowed because they exist in
// different scopes
public class ExampleA
{
    private int x = 1;

    public ExampleA(int x)
    {
        // There can be a local variable with the same name as a member; we use "this" to clarify which is the member
        this.x = x;
    }

    public int getX()
    {
        return x;
    }
}

public class ExampleB
{
    private int x = 2;

    public int getX()
    {
        return x;
    }
}

// Both of these objects have their own members called x and methods called getX()
ExampleA exampleA = new ExampleA(1);
ExampleB exampleB = new ExampleB();
exampleA.getX(); // this returns 1
exampleB.getX(); // this returns 2

// This is another ExampleA, which has its own scope as well
ExampleA exampleA2 = new ExampleA(2);
exampleA.getX(); // this still returns 1 because exampleA2 has its own scope
exampleA2.getX(); // and this returns 2
```

# Static
The static keyword changes the scope of the [[declaration]] that it's applied to and makes it more global. For [[member variables|Variable#Member variable]] and [[methods|Method]], this moves them from the scope of the [[object]] to the scope of the [[class]].
```java
// Java
public class ExampleC
{
    // There is only one x that all ExampleC objects share
    public static int x = 3;
}

// x is accessible through ExampleC rather than through an object of type ExampleC
System.out.println(ExampleC.x);
// This will cause an error because x is static
System.out.println(new ExampleC().x);
```
When [[local variables|Variable#Local variables]] are made static, they keep their state between [[function calls|Function call]] instead of going out of scope and being deleted. Static [[local variables|Variable#Local variables]] are only [[declared|Declaration#Variables]] once, so they should be [[initialized|Definition#Variables]] at the same time to prevent overwriting their state.
```java
// Java
// This function keeps track of how many times it has been called
int keepCount()
{
    // Note that this doesn't prevent another function from having a variable called counter, or allow another
    // function to use this variable
    static int counter = 0;
    return counter++;
}
keepCount(); // returns 0
keepCount(); // returns 1
keepCount(); // returns 2
```