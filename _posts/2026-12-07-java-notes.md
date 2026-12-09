---
title: Java Notes
date: 2026-12-07 10:00:00 -500
categories: [notes, java]
tags: [notes, java]
---

Readme file 

# Java!

### About Java:

- Java is a high-level
- object-oriented programming language.

### Short History:

1. Java was developed by James Gosling and his team at Sun Microsystems in 1991.
2. Its first name was Oak. Later it was renamed Java (after Java coffee).
3. First public release: 1995.
4. In 2010, Oracle Corporation bought Sun Microsystems.

### Where is Java used:

- Mobile apps (Android)
- Web applications and online banking (server side)
- Desktop software
- Big business (enterprise) applications
- Games, smart cards and small electronic devices

### First Program in Java:

*  First program in jave is simply to print 'Hello, Java!' like..

        class Hello {
          public static void main(String[] args) {
            System.out.println("Hello, Java!");
            }
        }

*  Explanation of Code:

        class Hello = Build class who name is Hello, and all code write inside the class.
        public = This is keyword that help to execute to JVM compiler.
        static = JVM call main() funtion without create object.
        String[] args = It is command-line arguments.
        System.out.println = This is one function that provid print on output screen.

### How Java Work:
---
![Java Work](https://github.com/user-attachments/assets/0a6ebe0c-5838-4324-b7f8-a4b53d1ba136)

* Image Explanation:

	Developer or programmer write source code[Java code] then compile with [javac] command this compiler compile code to Byte code.
	Byte code is runnable any operating system with JVM [Window, Linux, Mac like OS] but it needs different JVM to use different operating system.

### JVM [Java Virtual Machine]:

1. It needs to be install on every machine required to run Java Program.
2. While Java Program is Java Independent.
3. JVM is used to convert byte code to machine code.
4. JVM consist of JIT (Just-In-Time).
5.  Which is used to improve the performance by compiling the byte code to machine code.

### Java Complier & Java Interpreter:

* Java uses both a compiler and an interpreter.
* The compiler (javac) changes the source code into bytecode.
* the interpreter (JVM) runs that bytecode on any computer.

![Compiler and Interpreter](https://github.com/user-attachments/assets/f431d40e-fae5-4118-a26b-45a00fa5d901)


### JDK[Java Development Kit] & JRE[Java Runtime Environment]:

* JDK = JRE + development tools 
* JRE = JVM + library classes
    * Full Forms
        - JDK: Java Development Kit
        - JVM: Java Virtual Machine
        - JRE: Java Runtime Environment 
* Java Runtime Environment consists of a collection of libraries and other components for a Java Program.
* Java Runtime Environment provides a wide range of libraries to reuse the code already written.
* When we download the JDK, it gives JRE & JVM. 
* It includes components like a compiler, a debugger, and other tools for developing a Java Program.

![JDK Made](https://github.com/user-attachments/assets/d60ffd83-eaae-4fbe-8f49-9b3f0e4c87d9)

#### Difference Between JVM, JRE, JDK

| JVM | JRE | JDK |
| --- | --- | --- |
| Java Virtual Machine | Java Runtime Environment | Java Development Kit |
| Runs bytecode (interpreter + JIT compiler) | JVM + ready-made library classes (java.lang, java.util, etc.) | JRE + tools (javac, java, javadoc, jdb, jar) |
| It is part of the JRE | People who only run Java programs | Programmers who write Java programs |

### DataTypes in Java:

##### There are two types of DataTypes:
  1. Primitive Types
  2. Non-Primitive Types

    Primitive Types:
        - Basic data types.
        - Java has 8 primitive types.
        - They store simple values directly.

	  Non-Primitive Types:
        - Reference data types.
        - They are used to store complex data.
        - Examples: String, Array, Class and Interface.

| Primitive Types | Non-Primitive Types |
| --- | --- |
| Integer | Array |
| Float | Class |
| Character | Interfaces |
| Boolean | Strings |
| — | Enums |

![Data Type](https://github.com/user-attachments/assets/f5ab7cba-6048-4a24-87e8-f013901baf21)

* Example with Code: 
      
      class DataTypes {
        public static void main(String[] args) {
          byte b = 500;
          short s = 50000;
          int i = 150000;
          long l = 123456789L;
          float f = 5.75f;
          double d = 21.99;
          char c = 'D';
          boolean pass = true;
          
          System.out.println("byte : " + b);
          System.out.println("short : " + s);
          System.out.println("int : " + i);
          System.out.println("long : " + l);
          System.out.println("float : " + f);
          System.out.println("double : " + d);
          System.out.println("char : " + c);
          System.out.println("boolean : " + pass);
          }
      }

* Output:

      byte : 500
      short : 50000
      int : 150000
      long : 123456789
      float : 5.75
      double : 21.99
      char : D
      boolean : true

* All DataType together on above example...

### Conditional Statements and Looping

#### 1. Conditional Statements 

##### •  Many type of Conditional Statements in Java all are following...

1. if Statement: 
  * Executes a block of code only when a specified condition is true.
      
        - Syntax:
          if (condition){
            // Block of Code
          }

* Example with Code:

      int age = 20;
      if (age >= 18) {
          System.out.println("Eligible to vote.");
      }

2. if-else Statement: 
  * Executes one block of code if the condition is true, and an alternative block if it is false.
      
        - Syntax:
          if (condition){
            // Block of Code
          }else{
            // Block of Code
          }

* Example with Code:

        int number = 7;
        if (number % 2 == 0) {
            System.out.println("Even");
        } else {
            System.out.println("Odd");
        }

3. if-elseif-else Statement: 
  * Evaluates multiple conditions from top to bottom. As soon as a true condition is found, its block runs and the rest are skipped
      
        - Syntax:
          if (condition){
            // Block of Code
          }elseif{
            // Block of Code
          }else{
            // Block of Code
          }

* Example with Code:

        int score = 85;
        if (score >= 90) {
            System.out.println("Grade: A");
        } else if (score >= 80) {
            System.out.println("Grade: B");
        } else {
            System.out.println("Grade: C");
        }

4. Nested if
* Places an if (or if-else) statement inside another if block to check dependent, multi-layered conditions.

        - Syntax:
          if (condition){
              if (condition){
                // Block of Code
              }
            // Block of Code
          }
  
* Example with Code:

        int age = 25;
        boolean hasLicense = true;
        
        if (age >= 18) {
            if (hasLicense) {
                System.out.println("Allowed to drive.");
            }
        }


5. Ternary Operator (? :)
* A shorthand one-line alternative for simple if-else assignments.

        - Syntax:
          variable = (condition) ? valueIfTrue : valueIfFalse;

  
* Example with Code:

        int a = 10, b = 20;
        int max = (a > b) ? a : b;

6. switch Statement
* Tests a single variable against multiple constant case values. Use break to prevent execution from "falling through" into the next case, and default as a fallback.

        - Syntax:
            switch (expression) {
                case value1:
                    // Code block if expression == value1
                    break;
                case value2:
                    // Code block if expression == value2
                    break;
                default:
                    // Code block if no cases match (optional)
            }

* Example with Code:

        int day = 3;
        switch (day) {
            case 1:
                System.out.println("Monday");
                break;
            case 2:
                System.out.println("Tuesday");
                break;
            case 3:
                System.out.println("Wednesday");
                break;
            default:
                System.out.println("Other day");
        }

| **Construct** | **Best Used For** |
|---|---|
| **`if` / `if-else`** | Single conditions, ranges (`>` or `<`), and complex boolean logic (`&&`, `\|\|`). |
| **`if-else-if`** | Checking several distinct conditions sequentially. |
| **`switch`** | Comparing a single variable (integers, strings, enums) against fixed values. |
| **Ternary (`? :`)** | Assigning a value quickly based on a single true/false check. |

#### 1. Looping Statements 

##### •  Many type of Looping Statements in Java all are following...


1. The for Loop
* Use a for loop when you know the exact number of times you want to iterate. It combines initialization, condition checking, and updating into a single line.

        - Syntax:
          for (initialization; condition; update) {
              // Code to execute
          }

* Example with Code:

        for (int i = 1; i <= 5; i++) {
            System.out.println("Count: " + i);
        }

2. The Enhanced for Loop (for-each)
* Use this loop to easily iterate through elements in an array or a collection (like an ArrayList) without managing an index variable.

        - Syntax:
          for (dataType item : arrayOrCollection) {
              // Code to execute
          }

* Example with Code:

        String[] fruits = {"Apple", "Banana", "Mango"};
        for (String fruit : fruits) {
            System.out.println(fruit);
        }

3. The while Loop
* Use a while loop when you do not know the exact number of iterations beforehand and want the loop to run as long as a specific condition holds true. The condition is checked before the code runs.

        - Syntax:
          while (condition) {
              // Code to execute
          }

* Example with Code:

        int i = 1;
        while (i <= 5) {
            System.out.println("Count: " + i);
            i++;
        }

4. The do-while Loop
* Use a do-while loop when you want the code block to execute at least once, regardless of whether the condition is true or false. The condition is checked after the code runs.

        - Syntax:
          do {
              // Code to execute
          } while (condition);

* Example with Code:

        int i = 6;
        do {
            System.out.println("This prints once even though i > 5");
            i++;
        } while (i <= 5);

| **Loop Type** | **Best Used When...** |
|---|---|
| **`for`** | You know the exact number of iterations. |
| **`for-each`** | You are reading every item in an array or collection. |
| **`while`** | Iterations depend on a dynamic condition (may run 0 times). |
| **`do-while`** | The code must run at least once (e.g., user input menus). |