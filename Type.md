# Overview
Data is stored as [[series of binary numbers|Memory]] in programs; without context, it's impossible to interpret stored data correctly. In C++ and Java, this context comes in the form of types (also called "data types"). A type is a descriptor of how to read a piece of data; it says both how many bytes of storage it requires and what each byte means. All [[variables|Variable]] must be given given a type at [[declaration|Declaration]], and can only contain data of the matching type. Similarly, [[functions|Function]] must also specify what type they [[return|Return]] when they are declared, as well as the types of all [[arguments|Variable#Parameters and arguments]] that they take.

C++ and Java have several types built in, of which the following are the most common:
 * `char`: a single text character, or a small number
 * `int`: an integer
 * `float`: a [floating point](https://en.wikipedia.org/wiki/Floating_point) number (i.e. supports real numbers, not just integers)
 * `double`: a more precise floating point number
 * `bool` (C++) or `boolean` (Java): a boolean value, meaning either true (1) or false (0); essentially a single bit of information
 * `void`: the no-type type; used either to indicate a lack of data or to force the programmer to [[cast]] data before using it

These types are called "primitive types" because they are simple: a piece of data of a primitive type represents a single value with no behavior of its own. Types can also be [[user-defined|Class]] collections of data of other types.

# Further reading
[Fundamental types (Cppreference.com)](http://en.cppreference.com/w/cpp/language/types)

[Primitive Data Types (Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html)