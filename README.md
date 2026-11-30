# Java

Java is a high-level, class-based, object-oriented programming language developed by Sun Microsystems in 1995 and now maintained by Oracle.

- Java source code is compiled into bytecode, which is executed by the Java Virtual Machine (JVM).
- Java is a general-purpose language used for developing applications of different types.

### Features of Java
1. Object-Oriented: Supports classes, objects, inheritance, encapsulation, polymorphism, and abstraction.
2. Platform Independent: Java bytecode runs on different operating systems with a compatible JVM.
3. Robust: Provides strong type checking and exception handling to improve reliability.
4. Secure: Includes bytecode verification and built-in security APIs.
5. Multithreading: Supports the concurrent execution of multiple tasks.
6. Rich Standard Library: Provides APIs for collections, file handling, networking, and database connectivity.
7. Automatic Memory Management: Uses garbage collection to reclaim memory occupied by unreachable objects.
8. High Performance: Uses Just-In-Time (JIT) compilation to optimize program execution.

### Uses of Java
Java is widely used to develop applications across different platforms and industries. Some common uses include:

1. Mobile Applications: Used to develop Android applications and maintain existing Android projects.
2. Desktop Applications: Used to build graphical applications using JavaFX and Swing.
3. Web Applications: Used to develop web applications and REST APIs using frameworks such as Spring Boot.
4. Enterprise Applications: Used to build banking, e-commerce, and business management systems.
5. Game Development: Used to create games with frameworks such as LibGDX and jMonkeyEngine.
6. Big Data Applications: Used in distributed data processing and event-streaming systems such as Apache Hadoop and Apache Kafka.
7. Cloud Applications: Used to develop cloud-based applications, microservices, and backend services.
8. IoT and Embedded Systems: Used to develop applications for supported embedded devices and connected systems.
9. Database Applications: Uses JDBC to connect with relational databases and perform database operations.

### Java Variables
Variables in Java are named storage locations that hold data during program execution. Each variable has a type that determines the values it can hold and the operations that can be performed on it.

- Variables can be accessed and updated throughout their scope, subject to language rules.
- Local variables must be assigned a value before they are used.

##### Java Variable and Declaration
Declaration specifies the type and name of a variable, while initialization provides its initial value.
```
// Declaration 
dataType variableName;

// Declaration with initialization
dataType variableName = value;
```
A variable declaration with initialization consists of three components.

- Data Type specifies the type of data a variable can hold.
- Variable Name identifies the variable within its scope.
- Initial Value represents the value assigned during initialization.

##### Naming Rules of Java Variables
- Variable names can contain Unicode letters, digits, underscores (_), and dollar signs ($), subject to Java identifier rules.
- Names cannot begin with a digit.
- Reserved keywords such as int, class, and if cannot be used.
- Variable names are case-sensitive, so age and Age are different.
- Names cannot contain spaces.
- A single underscore (_) cannot be used as a variable name in Java 9 and later.

### Java Data Types
Java data types define the type of data a variable can store in a program. They help the compiler allocate memory efficiently and ensure type safety. Java provides two main categories: primitive and non-primitive data types.

- Memory allocation determines how much memory is required for each variable
- Operations support defines what operations can be performed on data
- Each data type has a default value when not initialized

##### Types of Data Types
Data types in Java define the kind of data a variable can hold and the memory required to store it. They are broadly divided into two categories:

- Primitive Data Types: Store simple values directly in memory.
- Non-Primitive (Reference) Data Types: Store memory references to objects.

1. Primitive Data Types
-> a. boolean, b. byte, c. char, d. short, e. int, f. long, g. float, h. double

A. Boolean
-> Represents one of two logical values: true or false. It is commonly used in conditions and control statements.

B. Byte Data
-> An 8-bit signed integer used to save memory in large numeric arrays.

C. Short Data
-> A 16-bit signed integer often used when memory is limited and values are moderate in size.

D. Int Data
-> A 32-bit signed integer and the most commonly used numeric data type.

E. Long Data
-> A 64-bit signed integer used when int is not sufficient for large values.

F. Float Data
-> A 32-bit single-precision floating-point type used for fractional values.

G. Double Data
-> A 64-bit double-precision floating-point type and the default for decimal numbers.

H. Char Data
-> A 16-bit Unicode character used to store single symbols or letters.

2. Non - Primitive Data Types
-> String, Class, Object, Interface, Array

A. String
-> String represents a sequence of characters enclosed in double quotes. Unlike C/C++, Java strings are objects and are immutable.

B. Class
-> A class is a user-defined blueprint that defines variables and methods. It represents a type of object and forms the foundation of Object-Oriented Programming.

C. Object
-> An Object is an instance of a class representing real-world entities. It has state (data), behavior (methods), and identity (unique reference).

D. Interface
-> An interface defines a contract of abstract methods that implementing classes must define. It provides a way to achieve abstraction and multiple inheritance in Java.

E. Array
-> An array stores multiple elements of the same type in a single structure. Java arrays are objects, dynamically allocated, and indexed from 0.


Advantages of Java Data Types
1. Provide type safety and help prevent invalid data assignments.
2. Make the code easier to understand and read.
3. Help use memory efficiently, especially with primitive data types.
4. Improve program performance when appropriate primitive types are used.
5. Allow Java to handle different kinds of data such as numbers, characters, boolean values, and objects.
6. Make programs easier to maintain and debug.
7. Help the compiler detect many type-related errors during compilation.

### Java Operators
Java operators are symbols used to perform operations on variables and values. They are used in calculations, comparisons, logical expressions, and value assignments.

- Operators can work with one, two, or three operands.
- Operator precedence and associativity determine how expressions are grouped.

1. Arithmetic Operators
-> Arithmetic operators perform mathematical operations such as addition, subtraction, multiplication, division, and remainder.

2. Unary Operators
-> Unary operators work on a single operand. They are used to increment, decrement, change the sign, or complement a value.

3. Assignment Operators
-> The assignment operator assigns a value from the right-hand side to a variable on the left. Since it has right-to-left associativity, the right-hand value must be declared or constant.

4. Relational Operators
-> Relational Operators are used to check for relations like equality, greater than, and less than. They return boolean results after the comparison and are extensively used in looping statements as well as conditional if-else statements.

5. Logical Operators
-> Logical Operators are used to perform "logical AND" and "logical OR" operations, similar to AND gate and OR gate in digital electronics. They have a short-circuiting effect, meaning the second condition is not evaluated if the first is false.

6. Ternary Operators
-> The Ternary Operator is a shorthand version of the if-else statement. It has three operands and hence the name Ternary. The general format is,
   Syntax:
   ```
   condition ? expression1 : expression2;
   ```

7. Bitwise and Shift Operators
-> Bitwise and shift operators perform operations on the binary representation of integer values.

   - Bitwise operators (&, |, ^, ~) manipulate individual bits using AND, OR, XOR, and complement operations.
   - Shift operators (<<, >>, >>>) move bits to the left or right.

8. instanceof Operator
-> The instanceof operator is used for type checking. It can be used to test if an object is an instance of a class, a subclass, or an interface.

##### Decision Making in Java - Conditional Statements
Decision-making statements in Java control the flow of a program by selecting which block of code to execute based on specified conditions.

- Use boolean expressions to evaluate conditions in if and if-else statements.
- Support single, multiple, and nested conditional checks.

Types of Decision-Making Statements
1. if Statement
The if statement is the simplest decision-making statement. It executes a block of code only if a given condition is true.

2. if-else Statement
The if-else statement allows you to execute one block if the condition is true and another block if it is false.

3. Nested-if Statement
A nested-if is an if statement inside another if statement. It is useful when a second condition depends on the first.

4. if-else-if ladder
The if-else-if ladder allows multiple independent conditions to be checked in order. As soon as one condition is true, its block executes, and the rest are skipped.

5. Switch Case
The switch statement is a multiway branch statement. It provides an easy way to dispatch execution to different parts of code based on the value of the expression.


### Java Methods
A method in Java is a block of code that performs a specific task. Methods help organize programs into smaller, reusable units.

- Methods can accept parameters and return values.
- Methods are declared inside classes or interfaces.

##### Components of a Method

1. Modifier: Specifies the method's accessibility or other properties, such as public or static.
2. Return Type: Specifies the type of value returned by the method. Use void if no value is returned.
3. Method Name: Identifies the method and is used to call it.
4. Parameters: Define the inputs accepted by the method.
5. Method Body: Contains the statements executed when the method is called.

The access modifier and parameters are optional. A method declared with a return type other than void must return a compatible value if it completes normally.

##### Why Use Methods?

- Reduce code duplication by reusing existing logic.
- Divide complex programs into smaller modules.
- Simplify debugging and testing.
- Make code easier to update and maintain.
