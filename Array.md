# Overview
An array is a [[data structure]] that holds multiple values of the same [[type]] in a certain order. An array is like a list with a certain number of slots (called "indices"), each of which can hold one value. Each index is numbered by its position in the array, starting with 0. Arrays have specific sizes that are set when the array is [[defined|Definition]], and this size can't be changed. Arrays are not [[classes|Class]] or [[objects|Object]] themselves (although they can contain [[objects|Object]]); they are built into the programming language like the [[primitive types|Type]].

# Creating an array
To [[declare|Declaration#Variables]] an array that contains values of a certain [[type]], add square brackets after the [[type]]:
```Java
// C++/Java
// Declare an array of integers called "arr"
int[] arr;
```
To [[define|Definition#Variables]] an array, either use the [[new]] [[operator]] on the desired [[type]] and specify the size of the array in square brackets. Each index of the array can then be accessed by using the square bracket [[operator]] on the array. Alternatively, an array initialzer can be used instead. Array initializers are comma-separated lists of values enclosed in curly brackets that can be used as a shortcut for [[defining|Definition]] arrays with specific starting values.
```java
// Java
// Declare and define an array of integers called "arr1" that has three indices
int[] arr1 = new int[3];
// Set the values of each index in arr1 to 1, 2, and 3 respectively
arr1[0] = 1; // Note that the start of the array is index 0...
arr1[1] = 2;
arr1[2] = 3; // ... and the end of the array is index 2

// Declare and define an array of integers called "arr2" that has three indices containing 1, 2, and 3
int[] arr2 = { 1, 2, 3 }; // This is an array initializer
```

# Further reading
[Arrays (Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/arrays.html)