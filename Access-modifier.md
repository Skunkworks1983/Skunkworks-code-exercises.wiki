# Overview
Access modifiers are [[keywords|Keyword]] that let programmers control where the different parts of a [[class]] can be used. In Java, there are three access modifiers:
1. The `public` modifier makes its target accessible everywhere.
2. The `private` modifier makes its target accessible only within the same [[class]].
3. The `protected` modifier makes its target accessible within the same [[class]] and any [[child classes|Inheritance]].

When no access modifier is used, the default level of access is called "package-private," which means that anything in the same [[package]] can access it.
```java
// Java
// This code is part of the "example" package. Each file can only be part of one package.
package example;
// This class declaration has no access modifier, so it is package-private. Code outside of the "example"
// package won't be able to use the AccessExample class.
class AccessExample
{
    // x is private, so it can only be used inside of the AccessExample class
    private int x = 1;
    // y is protected, so it can be used inside of AccessExample and any class that extends AccessExample
    protected int y = 2;
    
    // getX() is public, so it can be called from anywhere that has an AccessExample object
    public int getX()
    {
        return x;
    }
}

class AccessExampleChild extends AccessExample
{
    public int getY()
    {
        // Because the y member variable in AccessExample is protected, we can access it in a child class
        // (we can't do the same with x because it's private)
        return super.y;
    }
}

// These statements would be legal in another file in the example package because the access modifiers
// are permissive enough
AccessExample example1 = new AccessExample();
System.out.println(example1.getX());

AccessExampleChild example2 = new AccessExampleChild();
System.out.println(example2.getX());
System.out.println(example2.getY());

// These statements would not be legal
System.out.println(example1.x);
System.out.println(example1.y);
System.out.println(example2.x);
System.out.println(example2.y);
```
# Further reading
[Controlling Access to Members of a Class (Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/javaOO/accesscontrol.html)