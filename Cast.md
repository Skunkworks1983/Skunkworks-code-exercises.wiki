# Overview
Casting is forcing a program to interpret a certain piece of data as a specific [[type]]. This lets us convert data between [[types|Type]]. A cast is performed by adding the desired [[type]] in parentheses before the piece of data to convert. Trying to cast a piece of data to a [[type]] that it can't possibly be can cause errors.

```java
// Java
double x = 2.5;
// This casts x to int before comparing it with 2. Casting a double to an integer causes everything
// after the decimal point to be dropped in the conversion, which will make this conditional true.
if(((int) x) == 2)
{
    // Even though we cast x to int above, the variable still contains its original (double-type)
    // value, so this println() will still print "2.5"
    System.out.println(x);
}

// This will cause an error because the compiler doesn't know how to convert Strings to doubles
x = (double)"this is text, not a number";
```