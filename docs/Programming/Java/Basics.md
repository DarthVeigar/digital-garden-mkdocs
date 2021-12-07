## History

Java was created by James Gosling, Patrick Naughton, Chris Warth, Ed Frank and Mike Sheridan at Sun Microsystems in 1991 and was inspired by C and C++. From 1991-1995 it was called Oak. The Goal was to create a platform-indepent language. 1.7 (JDK 7) was the first major release of Java after Sun Microsystems was acquired by Oracle.

## Compiling and running Java code

The Java Compiler outputs bytecode, not executable machine code (binary). Bytecode is then executed by the Java run-time system, called the Java Virtual Machine (JVM). Java was made portable thanks to the JVM since just that part could be changed for each platform.

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/64fd0132-c009-4094-bbb8-4fca07ea401d/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/64fd0132-c009-4094-bbb8-4fca07ea401d/Untitled.png)

To write and execute Java Programs you need a Java Development Kit (JDK). The JDK supplies the Javac (Java Compiler) and java (the Java Interpreter). The Java Compiler requires source files to use the .java extension. In java all code must be inside a class. A file can however contain multiple classes. The main class name should always be capital and match the file name (also capital), because java is case sensitive.

To compile you need to use the javac command followed by the name of the source file:

`javac Example.java`

This then creates a file called Example.class which contains the non executable bytecode. To run the code use the the Java Interpreter, java, followed by the class name. When compiled a .class file is created for each class.

`java Example`