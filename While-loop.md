# Overview
While loops are [[control flow]] statements that let us repeat some code as long as some condition is true. Like an [[if statement|If-else statement]], a while loop has a conditional and a body. The conditional is checked, and if it's true, then the body is executed; this is repeated until the conditional is false. The body may be a single line of code, but it's typically a [[block]].

```java
// Java
// This while loop repeats its body forever because the conditional is the literal value true
while(true) // The part in parentheses is the conditional...
{ // ... and this block forms the body
    System.out.println("This statement will get printed over and over");
}

// This while loop will check if checkConditional() returns true, then execute the body and check
// checkConditional() again
while(checkConditional())
{
    System.out.println("This statement will get printed over and over until checkConditional() returns false");
}
```
# Further reading
[The while and do-while Statements (Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/while.html)