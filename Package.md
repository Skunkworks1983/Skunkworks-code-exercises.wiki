# Overview
Packages are how [[classes|Class]] in Java are organized. In a Java project, each directory that contains [[source code|Java Code]] files is a package. Each code file is part of exactly one package, which is determined by which directory the file is in. [[Classes|Class]] are similarly part of a package, which is the package that the file containing the [[class definition|Class#Definition]] is in. Packages can contain other packages. We can access the contents of a package in code by using its name followed by a period, just like with [[classes|Class]] and [[objects|Object]].
```java
// Java
// This makes the code in this file belong to the package "example". This also means that the file
// has to be in a folder named "example", and there can't be another package statement in this file.
package example;
// The Thing class is part of the example package
public class Thing
{
    // ...
}
```
```java
// Java
package other;
// This tells the compiler where to find the Thing class so that we can use it in this file
import example.Thing;

new Thing();
```

# Package paths
When a package is contained inside another package, we need to go through the outer package using the dot [[operator]] to get to the inner package, which we can again use the dot [[operator]] on to access its contents. The list of packages that you have to go through this way in order to find a certain [[class]] is called that [[class's|Class]] "package path." The package path is what we use in package and [[import]] statements at the start of files.
```java
// Java
// This makes the code in this file belong to the package "a.b.c", which should similarly be in a 
// folder called "c", inside a folder called "b", inside a folder called "a"
package a.b.c;
// This Thing class is part of the a.b.c package (the other Thing is still in the example package)
public class Thing
{
    // ...
}
```
```java
// Java
package other;
// This tells the compiler to look in package a.b.c for the Thing class, so we don't get mixed up
// with the other Thing class from the example package
import a.b.c.Thing;

new Thing(); // This will create an a.b.c.Thing
new example.Thing(); // We can also still create example.Things by specifying the package path
```
# Further reading
[What Is a Package? (Java Tutorials)](https://docs.oracle.com/javase/tutorial/java/concepts/package.html)