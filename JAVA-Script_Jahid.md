# JAVA SCRIPT
## Introduction

Syntax of Java Script is similar to JAVA. JavaScript and Java are completely different languages, both in concept and design. JavaScript was invented by Brendan Eich in 1995, and became an ECMA standard in 1997. `ECMA-262` is the official name of the standard. `ECMAScript` is the official name of the language. It is the programing language for the Web.

# Syntax And Semantics
Variables | Operators | Comments | Data Types 
----------|----------|---------|---------


### Variables

Java Script defines two types of values: 
* Fixed Values (**Literals**) 
* Variable values (**Variable**)

**Literals:** These are numbers like integer or decimal. For example:- (123, 12.43). It also can be String under single or double quote. For example:- "Hello" or 'Hello'.

**Variables:** It is used to store data values. There are three types of variables. These are:- `var`, `let`, `const`.
To assign values to the variables we use (`=`) sign. All Java script identifiers are **Case sensitive**. 
*Below an example is given that shows how to declare variables, assign variables.*
```
var x, y;
x = 5 + 6;
y = x * 10;
```
*These example shows declaring string. And the variables are **Case Sensitive**.*
```
let lastname, lastName;
lastName = "Jahid";
lastname = "Rahman";
```


***

### Operators

JavaScript also uses Arithmetic operators for performing mathematical calculations. `Add "+"` ; `Substract "-"` ; `Multiply "*"` ; `Divide "/"`; `Remainder "%"`; `Exponentiation "**"`; `Increment "++"` ; `Decrement "--"` .

There are also some Logical operators used by Java Script for conditional statement. These are: `AND "&&"` ; `OR "||"` ; `NOT "!"`. 

There are other operator used in conditional statement for comparison. Some include data types in comparison. Like: `Equal to "==="` ; `Not Equal "!==="`.
And some are ignore data type in comparison. These are : `Equal to "==="` ; `Not Equal "!==="`.


*These example uses '+' add in two ways. In case of integers it adds two numbers. And in case of Strings to concatenate two multiple strings.*
```
let x = 5 + 10;
let y = "5" + 1;
let z = "Hello" + 5;
let s = "How" + " " + "are you!"

Output_1: 15
Output_2: 51
Output_3: Hello5
Output_4: How are you!
```
Java Script also have **type operators** and **Bitwise Operators**. A table is given below showing the list of two types of operators:-

- **Type Operators**

Operator    |    Explanation    
--------------- | ---------------
typeof | Returns the type of a variable
instanceof|  Returns true if an object is an instance of an object type


*Below is an example of `Type Operators`:*

```
var myFun = new Function('5 + 2');
var shape = 'round';
var size = 1;

typeof myFun;       // returns "function"
typeof shape;       // returns "string"
typeof size;        // returns "number"
```

- **Bitwise Operators**

Operator    |    Explanation    
--------------- | ---------------
*&* | AND
*-* |  NOT 
 | |  OR
*^* | XOR  
 *<<* | Zero fill left shift 
 *>>* | Signed right shift 
 *>>>* | Zero fill right shift 

*Below is an example of `Bitwise operator`:*
```
// bitwise AND operator example
let a = 12; 
let  b = 25; 

result = a & b; 
console.log(result);

Output:- 8
///////////////////////

// bitwise OR operator example
let a = 12; 
let  b = 25; 

result = a | b; 
console.log(result);

output:- 29
```


***

### Comments

Comments are two types. These are:
1. **Single line**
**Single line comments** start with `//`. Any text between `//` and the end of the line will be ignored by JavaScript (will not be executed). These are much similar like JAVA. 

*Below is an example of **Single-Line Comment**:*
```
let x = 5;      // Declare x, give it the value of 5. These part is a comment(Not Executed).
let y = x + 2;  // Declare y, give it the value of x + 2. These part is comment(Not Executed).
```

2. **Multiple lines**
**Multi-line comments** start with `/*` and end with `*/`. Any text between `/*` and `*/` will be ignored by JavaScript. This example uses a multi-line comment (a comment block) to explain the code.

*Below is an example of **Multiple lines Comment**:*
```
/*
The code below will change
the heading with id = "myH"
and the paragraph with id = "myP"
in my web page
*/
document.getElementById("myH").innerHTML = "My First Page";
document.getElementById("myP").innerHTML = "My first paragraph.";
```

***

### Data Types

In programming, data types is an important concept. To be able to operate on variables, it is important to know something about the type. There are some data types listed below:

:point_right: **String**
> A string (or a text string) is a series of characters like "John Doe". Strings are written with quotes. You can use single or double quotes. You can  use quotes inside a string, as long as they don't match the quotes surrounding the string. 
*An example is given below:*
```
let answer2 = "He is called 'Johnny'";    // Single quotes inside double quotes
let answer3 = 'He is called "Johnny"';    // Double quotes inside single quotes
```

:point_right: **Numbers**
> JavaScript has only one type of numbers. Numbers can be written with, or without decimals. 
*An example is given below:*
```
let x1 = 34.00;     // Written with decimals
let x2 = 34;        // Written without decimals
```

:point_right: **Booleans**
> Booleans can only have two values: true or false. It is similar to java. It is used in conditional methods. 
*An example is given below:*
```
let x = 5;
let y = 5;
let z = 6;
(x == y)       // Returns true
(x == z)       // Returns false
```

:point_right: **Arrays**
> JavaScript arrays are written with square brackets. Array items are separated by commas.
*An example is given below:*
```
const cars = ["Saab", "Volvo", "BMW"];

```

:information_source: **Java Script Dynamics Data Types**
> JavaScript has dynamic types. This means that the same variable can be used to hold different data types. JavaScript evaluates expressions from left to right. Different sequences can produce different results. Let's explain that more clearly through a example:-

```
// Here at first the program treat 16,4 as numbers and ADD them. Then reaches the String.
let x = 16 + 4 + "Volvo";
Output: 20Volvo

// Here at first the program reaches String and treats the rest of the program as String.
let x = "Volvo" + 16 + 4;
Output: Volvo164
```
:sunglasses: This is something cool in JavaScript. :sunglasses:

***


# Data Structures And Libraries
Objects | Functions | Built-In Functions | Libraries 
----------|----------|---------|---------
