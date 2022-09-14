# Overview
The `break` and `continue` statements allow programmers to end a [[for loop]] or [[while loop]] early or skip ahead to the next iteration, respectively. They are usually paired with [[if-statements|if/else statement]] to change how the loop behaves when a certain condition is met.

# Break
The `break` statement is useful when there might be an unusual condition that warrants stopping a loop but doesn't fit well in the loop's conditional.

```java
// Java

// This function prints the numbers 1 through 10, or stops if the number is divisible by stopFactor
void countTo10Until(int stopFactor)
{
    // Count with i from 1 to 10...
    for(int i = 1; i <= 10; i++)
    {
        System.out.println(i);
        // ... but stop if i is divisible by the stopFactor argument
        if(i % stopFactor == 0)
        {
            // when this break statement runs, we immediately exit the loop...
            break;
        }
        // ... so this code won't get to run when i == stopAt
        System.out.println("and...");
    }
    
    // we'll print "done" after either the loop condition (i <= 10) is false or the break statement is run
    System.out.println("done");
}
```

# Continue
The `continue` statement is useful when part of a loop should be skipped if a certain condition is met, but the loop should keep going.
```java
// Java

// This function prints the numbers 1 through 10 but skips the number specified by toSkip
void countTo10WithSkip(int toSkip)
{
    // Loop from 1 to 10...
    for(int i = 1; i <= 10; i++)
    {
        // ... but skip the number specified by the toSkip argument
        if(i == toSkip)
        {
            // when the continue statement runs, we go back up to the loop conditional as if we had reached
            // the end of the loop body
            continue;
        }
        // we won't reach this line when i == toSkip because the continue statement will cause it to be skipped
        System.out.println(i);
    }
}
```

# Further reading
[Branching statements (Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/branch.html)