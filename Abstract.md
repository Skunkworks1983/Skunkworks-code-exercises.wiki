# Overview
The abstract [[keyword]] is a modifier for [[class]] and [[method]] [[declarations|Declaration]] that makes it so they don't need to contain all of the [[concrete details|Abstraction]] about their implementations. The opposite of an abstract [[class]] or [[method]] is a concrete one.

# Abstract classes
An abstract class is one that has one or more [[methods|Method]] left undefined. These incomplete [[classes|Class]] aren't meant to be used on their own, but rather as building blocks for other classes to use through [[inheritance]]. Abstract classes can't be [[instantiated|Object]] themselves--they have to have a concrete [[class]] that [[inherits|Inheritance]] from them in order for them to be used.

# Abstract method
An abstract method is one that doesn't have a method body. If a class [[inherits|Inheritance]] from an abstract class, then it must implement all of the abstract class's abstract methods in order to be [[instantiated|Object]].
```java
// Java
// Create an abstract class called ParentClass
public abstract class ParentClass
{
    // ParentClass has one abstract method, doThing(), which has no body
    public abstract void doThing();

    // ParentClass also has another method, doAnotherThing(), which is not abstract
    public void doAnotherThing()
    {
        System.out.println("ParentClass has done a thing");
    }
}

// ChildClass is a concrete class which inherits from ParentClass
public class ChildClass extends ParentClass
{
    // doThing() is an abstract method from ParentClass, so it's marked with the @Override annotation
    @Override
    public void doThing()
    {
        System.out.println("ChildClass has done a thing");
    }
}

// Create a new instance of ChildClass
ChildClass example = new ChildClass();
// Call the ChildClass's version of doThing(), which prints "ChildClass has done a thing"
example.doThing();
// Call doAnotherThing() from the ParentClass, which prints "ParentClass has done a thing"
example.doAnotherThing();

// This is illegal because ParentClass is abstract
ParentClass example2 = new ParentClass();