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
A for loop lets programmers consolidate the statements that include the [[variable]] `i` in the sample above into one line, which makes it easier to keep track of when the loop will start and end.
```java
// Java
// This loop will also print every integer from 0 to 9
for(int i = 0; i < 10; i++)
{
    System.out.println(i);
}
```
A [[while loop]] only has a conditional in the parentheses before the [[body|Block]], but a for loop has two other expressions there as well, for a total of three expressions separated by semicolons. The first expression is the [[initialization|Definition#Variables]], which happens one time before the loop starts, and should set up whatever variable that the for loop will use to keep track of how many times it should run. The second expression is  the conditional, which works the same way as with a [[while loop]]: the conditional is checked and the loop's [[body|Block]] is run if the conditional is true, and this cycle repeats until the conditional is false when checked. The conditional should be based (in some way) on the [[variable]] that the initialization expression created, like checking if it's less than a certain number. The last expression is the incrementer, which should update the [[variable]] that the initialization expression created in a way that will eventually lead to the conditional being false. The [[variable]] used in these expressions is typically called `i`, which stands for "iteration" or "index".

# For-each loop
There is also a variation of the for loop, called the for-each loop, which can be used to iterate over each item in certain kinds of [[data structures|Data structure]]. A common pattern when using for loops is to get some item from a collection of items each iteration and do something with it:
```java
// Java
// This function uses a for loop to print each integer in an array
void printIntsFromArray(int[] input)
{
    for(int i = 0; i < input.length; i++)
    {
        int value = input[i];
        System.out.println(value);
    }
}
```
In cases like this, where what matters is that every item in a collection has something done with it in order, the for-each loop can be used instead to simplify things. Rather than keeping track of which index of `input` to get `value` from using `i`, the for-each loop will handle this for us and give us the next `value` each time the [[body|Block]] runs. To use a for-each loop, instead of the three expressions that a for loop uses, we instead specify a collection that the loop iterates over (i.e. does something once for each item), and [[declare a variable|Declaration#Variables]] that matches the type of that collection:
```java
// Java
// This function does the same thing, but uses a for-each loop instead
void printIntsFromArray(int[] input)
{
    // Here, we declare an int called "value", which the loop will define using the items in "input"
    for(int value: input)
    {
        // The loop body will run once for each item in input, and the current item is stored in value
        System.out.println(value);
    }
}
```
The disadvantage of for-each loops is that they can't keep track of where the current item belongs in the [[data structure]] being iterated over. This means that they should not be used for replacing or deleting items in a collection.

# Further reading
[The for Statement (Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/for.html)