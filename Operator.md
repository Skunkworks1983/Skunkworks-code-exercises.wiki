# Overview
An operator is a symbol (or a group of symbols) that is used to perform an operation. These can be mathematical (like "+" for addition or "*" for multiplication), logical (like "==" for checking if two things are equal), or programmatic (like "." for accessing things inside an [[object]]). The things that operators perform their operations on are called "operands." Operators can require different numbers of operands; for example, the addition operator needs two things to add together, while the increment operator ("++") needs only one thing to increment. An operator that takes one operand may be said to be "unary" while an operator that takes two operands may be "binary." Operators usually require their operands to be specific [[data types|Type]], but can have different behaviors with different [[types|Type]], which is called "operator overloading." In C++, programmers can create their own operator overloads, but in Java, only the ones built in to the language are allowed.

```java
// Java
// There are two operators here: the assignment-equals operator ("=") performs an assignment operation by setting
// the left-hand operand's value equal to the right-hand operand's value, and the addition operator ("+") does
// addition. The left operand to "=" is "a", and the right is "1 + 2". The left operand to "+" is 1, and the right
// is 2.
int a = 1 + 2;

// Two strings can be added together using the String overload of the addition operator.
String str = "first string" + "second string"; // str will end up with the value "first stringsecond string"
```


# Further reading
[Operators (Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/operators.html)