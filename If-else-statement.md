# Overview
If-else statements are [[control flow]] statements that let our code make a single decision based on a condition. The simplest if statement has two parts: a conditional and a body. The conditional is something that is (or evaluates to) a boolean value, and if that value is true, then the code in the body is executed. If statements can also be made into if-else statements, where there is one body [[block]] that executes when the conditional is true and another body [[block]] that executes when the conditional is false.

```java
// Java
// This if statement will always execute its body because the conditional is the literal value "true"
if(true) // The part in parentheses is the conditional...
{ // ... and this block forms the body
    System.out.println("Yes!");
}

// This if statement will execute its body if the checkCondition() function returns true, and the else
// statement will execute its body otherwise 
if(checkCondition())
{
    System.out.println("Yes!");
}
else
{
    System.out.println("No!");
}
```

If-elses can also be chained together, so that the first if condition is checked, and then if it's false, then the second if condition is checked, and so on.
```java
// Java
if(checkCondition())
{
    System.out.println("The first condition is true");
}
else if(checkAnotherCondition())
{
    System.out.println("The first condition was false, but the second condition is true");
}
else
{
    System.out.println("Neither the first nor second conditions were true");
}
```

# Further reading
[The if-then and if-then-else Statements (Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/if.html)