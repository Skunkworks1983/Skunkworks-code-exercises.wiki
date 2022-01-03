# Overview
Comments are non-code text in a code file. Any text in a comment is not [[compiled|Compiler]] or executed when the program runs. They are most commonly used for documentation, although they can also be used to temporarily remove a line of code without deleting it. When code is removed by being put into a comment, it is said to be "commented out."

C++ and Java have two types of comments: line comments and block comments. Line comments start with two slashes (`//`) and continue until the end of the line that they start on. Block comments start with a slash followed by an asterisk (`/*`) and continue until reaching an asterisk followed by a slash (`*/`), which allows them to span multiple lines. All of the code samples in this wiki include comments describing what the code in the sample does.
```java
// Java
// All of this line is a line comment
String notAComment = "this part of the line is not a comment and will be compiled"; // but this part is a comment
// String comment = "there's code on this line, but it's commented out";
/*
* This is a block comment. It spans multiple lines.
* The asterisks at the start of each line aren't required, but they help make it clear that all of this is
* still inside the block comment.
*/
```