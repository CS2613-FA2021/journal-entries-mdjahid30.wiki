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
Objects | Functions | Data Structures | Libraries 
----------|----------|---------|---------

### :hourglass:Objects

JavaScript is an Object Oriented Programming (OOP) language. A programming language can be called *object-oriented* if it provides four basic capabilities: 

- [ ] *Encapsulation* -> the capability to store related information, whether data or methods, together in an object.
- [ ] *Aggregation* −> the capability to store one object inside another object.
- [ ] *Inheritance* −> the capability of a class to rely upon another class (or number of classes) for some of its properties and methods.
- [ ] *Polymorphism* −> the capability to write one function or method that works in a variety of different ways.

Objects are composed of attributes. If an attribute contains a function, it is considered to be a method of the object, otherwise the attribute is considered a property. Object properties can be any of the three primitive data types, or any of the abstract data types, such as another object. Object properties are usually variables that are used internally in the object's methods, but can also be globally visible variables that are used throughout the page. The syntax for adding a property to an object is : 

`objectName.objectProperty = propertyValue;`

For example − The following code gets the document title using the "title" property of the document object.

`var str = document.title;`

*Let's go through different types of Object in Java Script.*

:drop_of_blood: **Arrays Object** :drop_of_blood:

The Array object lets you store multiple values in a single variable. It stores a fixed-size sequential collection of elements of the same type. An array is used to store a collection of data, but it is often more useful to think of an array as a collection of variables of the same type. The syntax to create an Array object -
`var fruits = new Array( "apple", "orange", "mango" );`
The Array parameter is a list of strings or integers. When you specify a single numeric parameter with the Array constructor, you specify the initial length of the array. You can create array by simply assigning values as follows −

`var fruits = [ "apple", "orange", "mango" ];`

The three major properties of Array are:-
  1. **index** -> The property represents the zero-based index of the match in the string.
  2. **input** -> This property is only present in arrays created by regular expression matches.
  3. **length** -> Reflects the number of elements in an array.

A couple of methods of **Array Object** is described below:-

Method    |    Description    
--------------- | ---------------
*indexOf()* | Returns the first (least) index of an element within the array equal to the specified value, or -1 if none is found.
*join()* |  Joins all elements of an array into a string.
 *lastIndexOf()* |  Returns the last (greatest) index of an element within the array equal to the specified value, or -1 if none is found.
*map()* | Creates a new array with the results of calling a provided function on every element in this array.
 *pop()* | Removes the last element from an array and returns that element.
 *push()* | Adds one or more elements to the end of an array and returns the new length of the array.


:hourglass_flowing_sand: **Date Object** :hourglass_flowing_sand:

The Date object is a datatype built into the JavaScript language. Date objects are created with the `new Date( )`. Once a Date object is created, a number of methods allow you to operate on it. Most methods simply allow you to get and set the year, month, day, hour, minute, second, and millisecond fields of the object, using either local time or UTC (universal, or GMT) time. You can use any of the following syntaxes to create a Date object using **Date()** constructor.
`new Date( )`
`new Date(milliseconds)`
`new Date(datestring)`
`new Date(year,month,date[,hour,minute,second,millisecond ])`

The two properties of Array are:-
  1. **constructor** -> Specifies the function that creates an object's prototype.
  2. **prototype** -> The prototype property allows you to add properties and methods to an object.

A couple of methods of **Date Object** is described below:-

Method    |    Description    
--------------- | ---------------
*Date()* | Returns today's date and time
*getDate()* |  Returns the day of the month for the specified date according to local time.
 *getDay()* |  Returns the day of the week for the specified date according to local time.
*valueOf()* | Returns the primitive value of a Date object.
 *Date.parse()* | **Static Method,**Parses a string representation of a date and time and returns the internal millisecond representation of that date.
 *Date.UTC()* | **Static Method,**Returns the millisecond representation of the specified UTC date and time.




:triangular_ruler: **Math Object** :triangular_ruler:

The math object provides you properties and methods for mathematical constants and functions. Unlike other global objects, Math is not a constructor. All the properties and methods of Math are static and can be called by using Math as an object without creating it. The Syntax we use for Math object:-

`var pi_val = Math.PI;`
`var sine_val = Math.sin(30);`

Few properties of Array are:-
  1. **PI** -> Ratio of the circumference of a circle to its diameter, approximately 3.14159.
  2. **LN10** -> Natural logarithm of 10, approximately 2.302.
  3. **LOG10E** -> Base 10 logarithm of E, approximately 0.434.
  4. **SQRT2** -> Square root of 2, approximately 1.414.

A couple of methods of **Math Object** is described below:-

Method    |    Description    
--------------- | ---------------
*abs()* | Returns the absolute value of a number.
*acos()* |  Returns the arccosine (in radians) of a number.
 *ceil()* |  Returns the smallest integer greater than or equal to a number.
*floor()* | Returns the largest integer less than or equal to a number.
 *max()* | Returns the largest of zero or more numbers.
 *min()* | Returns the smallest of zero or more numbers.



### :hourglass:Functions

A JavaScript function is defined with the function keyword, followed by a name, followed by parentheses (). Function names can contain letters, digits, underscores, and dollar signs (same rules as variables). The parentheses may include parameter names separated by commas: **(parameter1, parameter2, ...)**. The code to be executed, by the function, is placed inside curly brackets: `{}`. When JavaScript reaches a **return statement**, the function will stop executing. *A simple function is shown below:-*

```
function multiply(num1,num2) {
   return num1*num2
}
// Calling a function
console.log(multiply(5,3));

```
There are couple ways function can be used in JavaScript. Like:-

* **Function Expression:**

A JavaScript function can also be defined using an expression. A function expression can be stored in a variable. Later this function can be used as an variable. This type of function is known as a Anonymous Function. *An example is given below:-*
```
var x = function (a, b)
       {return a * b};

var y = x(4, 3);
```

* **Function Constructor:**

Functions can also be defined with a built-in JavaScript function constructor called Function(). This is quite similar to java. You can create more than one object with same values with the help of a constructor.*An example is given below:-*
```
function Student(name, id) {
this.name = name;
this.id = id;
}

var Student1 = new Student("jahid",2342); //Student object created.
var Student2 = new Student("Arif",5683); //Student object created.

```


* **Function Hoisting:**

Hoisting is JavaScript's default behavior of moving declarations to the top of the current scope. Hoisting applies to variable declarations and to function declarations. Because of this, JavaScript functions can be called before they are declared. *An example is given below:-*
```
add(5,7);
function add(x,y){
   return x+y;
}
```

* **Self-Invoking Functions:**

A self-invoking expression is executed automatically, without being called. Function expressions will execute automatically if the expression is followed by (). *An example is given below:-*
```
(function () {
  let x = "Hello!!";  
})();
```
### :hourglass:Data Structures

* **Linked List:**

A linked list is a linear data structure similar to an array. However, unlike arrays, elements are not stored in a particular memory location or index. Rather each element is a separate object that contains a pointer or a link to the next object in that list. Each element (commonly called nodes) contains two items: the data stored and a link to the next node.
*An example is given below:-*
```
const LinkedList = function() {
  this.head = null;
  this.size = 0;
}
const linked_list = new LinkedList();
```

* **Binary Search Tree:**

Binary Search Tree is a tree-like data structure with a single root at the very top. They are a great way to store numeric values as their ordered nature allows for fast search and lookups. Compared to a normal tree, BST has the following properties:

1. every left child has a smaller value than its parent
2. every right child has a larger value than its parent
3. every node can contain from 0 to 2 children.
*An example is given below:-*
```
 function TreeNode(val, left, right) {
     this.val = val
     this.left = left
     this.right = right
 }
```

### :hourglass:Libraries

Libraries in programming languages are collections of prewritten code that users can use to optimize tasks. In javascript libraries are used widely to create different kind of applications and for web-development. A couple of interesting libraries are described below:

* **jQuery:**

The purpose of jQuery is to make it much easier to use JavaScript on your website. jQuery takes a lot of common tasks that require many lines of JavaScript code to accomplish, and wraps them into methods that you can call with a single line of code. jQuery also simplifies a lot of the complicated things from JavaScript, like AJAX calls and DOM manipulation. jQuery also lets developers retrieve information without refreshing a page. *A sample code of jQuery is given below:*
```
//For finding HTML element by class name
//JavaScript
myElements = document.getElementsByClassName("intro");

//jQuery
myElements = $(".intro");
```

* **React:**

React is a JavaScript library for building user interfaces. One of the most important aspects of React is the fact that you can create components, which are like custom, reusable HTML elements, to quickly and efficiently build user interfaces. 


Some new libraries of JavaScript: 
https://www.freecodecamp.org/news/10-javascript-libraries-you-should-try/


***




# Supported Paradigms

Object-Oriented | Functional Programming | Procedural Programming 
----------|----------|---------

### :hourglass:Object-Oriented

JavaScript is not a class-based object-oriented language. But it still has ways of using object oriented programming (OOP).JavaScript leverages its prototype nature to welcome OOP developers to its ecosystem. It also provides easy ways to creating prototypes and organize related data. JavaScript is a very good language to write object oriented web apps. It can support OOP because supports inheritance through prototyping also properties and methods. You can have polymorphism, encapsulation and many sub-classing paradigms.

*An example is given below:-*

```
class Dog {
    constructor(name, birthday) {
        this.name = name;
        this.birthday = birthday;
    }

    //Declare private variables
    _attendance = 0;

    getAge() {
        //Getter
        return this.calcAge();
    }

    calcAge() {
        //calculate age using today's date and birthday
        return Date.now() - this.birthday;
    }
    
    bark() {
        return console.log("Woof!");
    }

    updateAttendance() {
        //add a day to the dog's attendance days at the petsitters
        this._attendance++;
    }
}
```

### :hourglass:Functional Programming

Functional Programming is a programming paradigm where you mostly construct and structure your code using functions. These functions take input which is called as arguments then shows the output based on the inputs being taken which, given the same input always results in the same output. It doesn’t allow any mutation nor shared state, as functions should remain pure and true to their expression under this paradigm. It is declarative rather than imperative/procedural. 
* **First-Class:**
Functional Programming is its functions are first-class citizens: you can always insert functions inside a function without any restrictions present.
```
function executeFunctions(x, y) {
   const add = (x, y) => x + y;
   const subtract = (x, y) => x — y;
   console.log(`sum: ${add(x,y)}`);
   console.log(`difference: ${subtract(x,y)}`);
}

```
* **Higher-Order Functions:**
A higher-order function is a function that gets a function as an argument. It may or may not return a function as its resulting output.
```
function greaterThan(n) {
   return x => x > n;
}
let greaterThanTwo = greaterThan(2);
console.log(greaterThanTwo(5));

```
* **Function Composition:**
Function Composition is an act of composing/creating functions that allow you to further simplify and compress your functions by taking functions as an argument and return an output. It may also return another function as its output other than numerical/string values.

```
var compose = (f, g) => (x) => f(g(x));
```


### :hourglass:Procedural Programming

JavaScript support Procedural programming along with OOP. Procedural programming uses a structured approach to coding the program where the functionality of the program is broken down into a number of functions or subroutines to make it easier to follow and reduce the need to repeat code. This is mainly used to make code easier to read, easier to follow/debug and lets you abstract commonly used chunks of code into well written snippets of code. 

```
const button = document.querySelector('button');

const doSomething = () => {
  // do something...
}
```
In this snippet, we have four steps:
1. Get access to the first <button> element and store it in a constant (button)
2. Define a function doSomething
3. Add an event listener to the button and run doSomething upon a click event
4. Execute any code inside of doSomething

button.addEventListener('click', doSomething);

***


# Under the Hood

Scripting Language | Memory Management | Pros & Cons
----------|----------|---------

### :hourglass:Scripting Language
A **scripting language** is a programming language that is interpreted. It is translated into machine code when the code is run, rather than beforehand. Scripting languages are often used for short scripts over full computer programs. ***JavaScript***, ***Python***, and ***Ruby*** are all examples of scripting languages. Scripting language (also known as scripting, or script) is a series of commands that are able to be executed without the need for compiling. Scripting languages use a program known as an interpreter to translate commands and are directly interpreted from source code, not requiring a compilation step. Other programming languages, on the other hand, may require a compiler to translate commands into machine code before it can execute those commands.

There are two types of scripting languages: ***server-side*** and ***client-side***. The only significant difference between the two is that the former requires a server for its processing. 
*Some examples of cilent-side and server-side scripting language is given below:*
**Client-Side** | **Server-Side**
----------|----------
JAVA | CSS
Node.js | JavaScript
Python | HTML

### :hourglass:Memory Management

Low-level languages like C, have manual memory management primitives such as malloc() and free(). In contrast, JavaScript automatically allocates memory when objects are created and frees it when they are not used anymore (garbage collection). This automaticity is a potential source of confusion: it can give developers the false impression that they don't need to worry about memory management.

* **Memory Life cycle:**

> Regardless of the programming language, the memory life cycle is pretty much always the same:
> 1. Allocate the memory you need
> 2. Use the allocated memory (read, write)
> 3. Release the allocated memory when it is not needed anymore

* **Allocation of Memory:**

> *Value initialization*: In order to not bother the programmer with allocations, JavaScript will automatically allocate memory when values are initially declared.

> *Allocation via function calls*: Some function calls result in object allocation.

> *Using values*: Using values basically means reading and writing in allocated memory. This can be done by reading or writing the value of a variable or an object property or even passing an argument to a function.

* **Release of Memory:**
> The majority of memory management issues occur at this phase. The most difficult aspect of this stage is determining when the allocated memory is no > > longer needed. Low-level languages require the developer to manually determine at which point in the program the allocated memory is no longer needed > and to release it. Some high-level languages, such as JavaScript, utilize a form of automatic memory management known as garbage collection (GC). The purpose of a garbage collector is to monitor memory allocation and determine when a block of allocated memory is no longer needed and reclaim it. This automatic process is an approximation since the general problem of determining whether or not a specific piece of memory is still needed is undecidable.

### :hourglass:Pros & Cons
There are a lot of pros and cons of JavaScript. Some of them are described below:-
**Pros:**
* Full integration with HTML/CSS.
* Support by all major browsers and enabled by default.
* No requirement to compile, although occasionally it is necessary.
* Easy to transfer between operating systems.
* Scripting languages make web pages look awesome.
* Easier to learn and write.

**Cons:**
* JavaScript on a webpage may not read/write arbitrary files on the hard disk, copy them or execute programs. It has no direct access to OS functions.
* JavaScript from one page may not access the other if they come from different sites (from a different domain, protocol or port).
* JavaScript can easily communicate over the net to the server where the current page came from. But its ability to receive data from other sites/domains is crippled.
