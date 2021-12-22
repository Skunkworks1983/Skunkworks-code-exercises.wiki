# Overview
A for loop is a specialized version of the [[while loop]] that is ideal for when the programmer knows how many times the loop should repeat ahead of time. The most common way that a for loop is used is to repeat some code a specific number of times. Doing this with a while loop would look like this:
```java
// Java
// This while loop will print every integer from 0 to 9
int i = 0;
while(i < 10)
{
    System.out.println(i);
    i++;
}
```
A for loop lets programmers consolidate the statements that include the variable `i` in the sample above into one line, which makes it easier to keep track of when the loop will start and end.
```java
// Java
// This loop will also print every integer from 0 to 9
for(int i = 0; i < 10; i++)
{
    System.out.println(i);
}
```
# Further reading
[The for Statement (Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/for.html)