# Overview
In Java, import statements let us use [[classes|Class]] from other [[packages|Package]] without specifying the full [[package path|Package#Package paths]] every time. An import statement is the `import` [[keyword]] followed by the [[fully-qualified|Package#Package paths]] name of a [[class]] to import. [[Static|Scope#Static]] [[functions|Function]] and [[variables|Variable]] can also be imported by adding the [[static|Scope#Static]] [[keyword]] after the import [[keyword]].
```java
// Java
// Import the ArrayList class from the java.util package
import java.util.ArrayList;

// Now, when we use ArrayList, we don't have to specify that the package path is java.util
ArrayList<Integer> list = new ArrayList<>();
```