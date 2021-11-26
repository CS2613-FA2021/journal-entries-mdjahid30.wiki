## Introduction:
**MATLAB** is a programming language developed by ***MathWorks***. It started out as a ***matrix programming language*** where linear algebra programming was simple. It allows matrix manipulations; plotting of functions and data; implementation of algorithms. It can be run both under interactive sessions and as a batch job. MATLAB is a ***fourth-generation high-level programming language*** and interactive environment for numerical computation, visualization and programming.


***

# Syntax and Semantics:
Variables | Operators | Comments | Data Types 
----------|----------|---------|---------

### :sparkle:Variables:sparkle: 
In MATLAB environment, every variable is an array or matrix. We can assign variables in a simple way. We can have multiple assignments on the same line.

*Some example code is given below:*
```Matlab
   x = 3	               % defining x and initializing it with a value.
   x = sqrt(9)                 % defining x and initializing it with a expression.

   a = 2; b = 7; c = a * b     % defining multiple variables.
```  
There are two special command that is a bit different from other language so far. The `who` and `whos` command displays all the variables that have been used and also some information about the variables. 

*An example code is given below:*
```Matlab
   who   % returns only variable name.
   output: Your variables are:
           a    ans  b    c 

  whos  % return a little more about variables
  output:
   Attr Name        Size        Bytes      Class
  ==========       ======       ======    ====== 
   a                1x1           8        double
   ans              1x70         757        cell
   b                1x1           8        double
   c                1x1           8        double
```
In **Matlab** all the variables are saved in the workspace. So, we can delete any specific variable or all the variables when we don't need it anymore.
We use `clear variable_name` to delete a specific variable and  `clear` to delete all the variables. And if we want to clear the workspace we simply use `clc`.
 
### :sparkle:Data Types:sparkle: 
MATLAB does not require any type declaration or dimension statements. Whenever MATLAB encounters a new variable name, it creates the variable and allocates appropriate memory space. If the variable already exists, then MATLAB replaces the original content with new content and allocates new storage space, where necessary.
*An example code is given below:*
```Matlab
   x = 10        % creates a 1-by-1 matrix named 'x' and stores the value 10 in it.
```
Some of the main Data types that are used more often are listed below: 
Data Type    |    Explanation    
--------------- | ---------------
Integer | Represent a whole number
Float | Represent a decimal number
String | Represent a string
Tables | Represent arrays in tabular form
Timetables | Represent Time-stamped data in tabular form
Cell Arrays | Arrays that can contain data of varying types and sizes
Structures | Arrays with named fields that can contain data of varying types and sizes

MATLAB provides various functions for converting, a value from one data type to another. The following table shows the data type conversion functions:
 Function    |    Explanation    
--------------- | ---------------
mat2str	Convert | matrix to string
num2str	Convert | number to string
cell2mat | Convert cell array to numeric array
cell2struct | Convert cell array to structure array
struct2cell | Convert structure to cell array
mat2cell | Convert array to cell array with potentially different sized cells
num2cell | Convert array to cell array with consistently sized cells


### :sparkle:Operators:sparkle: 
An operator is a symbol that tells the compiler to perform specific mathematical or logical manipulations. MATLAB is designed to operate primarily on whole matrices and arrays. Therefore, operators in MATLAB work both on scalar and non-scalar data. We will discuss the major operators below:-

* Arithmetic Operators:

Operator    |    Explanation    
--------------- | ---------------
*+* | Addition
*-* | Substraction
*| Matrix multiplication
*.** | Array multiplication
*/*  | Matrix right division
*./*  | Array right division
*\*   | Matrix left division
*.\*  | Array left division
*^*   | Matrix power
*.^*  | Array power
*'*   | Matrix transpose
*.'*  | Array transpose

* Relational Operators:

Operator    |    Explanation    
--------------- | ---------------
*<* | Less than
*<=* | Less than or equal to
*>* | Greater than
*>=* | Greater than or equal to
*==* | Equal to
*~=* | Not equal to

* Bitwise Operators:

Operator    |    Explanation    
--------------- | ---------------
bitand(a,b) | Bit-wise AND
bitcmp(a) | Bit-wise complement
bitor(a,b) | Bit-wise OR
bitxor(a,b) | Bit-wise XOR

* Set Operators: 

Operator    |    Explanation    
--------------- | ---------------
intersect(A,B) | Set intersection of two arrays; returns the values common to both A and B
setxor | Sets exclusive OR of two arrays
union | Sets union of two arrays
unique | Unique values in array


### :sparkle:Comments:sparkle:
To add comments to MATLAB code, we use the percent `%` symbol. Comment lines can appear anywhere in a code file, and we can append comments to the end of a line of code.

*An example code is given below:*
```Matlab
   y = sum(x)           % This is a single line comment

  y = magic(x)
   %{
   This whole
   block  
   is a comment
   %}
```

***

 # Data structures and Libraries:

Functions | Arrays | Structures | Libraries 
----------|----------|---------|---------

### :eight_pointed_black_star:Functions:eight_pointed_black_star: 
A function is a group of statements that together perform a task. In MATLAB, functions are defined in separate files. The name of the file and of the function should be the same. Functions operate on variables within their own workspace, which is also called the ***local workspace***, separate from the workspace you access at the MATLAB command prompt which is called the ***base workspace***. Functions can accept more than one input arguments and may return more than one output arguments.

*An example code is given below:*
```Matlab
function max = mymax(n1, n2, n3, n4, n5)

%This function calculates the maximum of the five numbers given as input.
max =  n1;
if(n2 > max)
   max = n2;
end
if(n3 > max)
   max = n3;
end
if(n4 > max)
   max = n4;
end
if(n5 > max)
   max = n5;
end

% we can call the function as −
   mymax(34, 78, 89, 23, 11)     % return 89
```

* **Nested Function**
> You can define functions within the body of another function. These are called nested functions. A nested function contains any or all of the components of any other function. Nested functions are defined within the scope of another function and they share access to the containing function's workspace.

*An example code is given below:*
```Matlab
function [x1,x2] = quadratic2(a,b,c)
   function disc  % nested function
      d = sqrt(b^2 - 4*a*c);
   end   % end of function disc
disc;
x1 = (-b + d) / (2*a);
x2 = (-b - d) / (2*a);
end   % end of function quadratic2
```

* **Anonymous Function**
> An anonymous function is like an inline function in traditional programming languages, defined within a single MATLAB statement. We can define an anonymous function right at the MATLAB command line or within a function or script. This way you can create simple functions without having to create a file for them.
*An example code is given below:*
```Matlab
power = @(x, n) x.^n;
result1 = power(7, 3)     % result1 = 343
result2 = power(4, 2)     % resul2 = 16
```

### :eight_pointed_black_star:Arrays:eight_pointed_black_star: 
All variables of all data types in MATLAB are multidimensional arrays. A vector is a one-dimensional array and a matrix is a two-dimensional array. There are some function that create some special arrays. We are going to discuss some of them here.
* **zeros():**
> The zeros() function creates an array of all zeros.
* **ones():**
> The ones() function creates an array of all ones
* **eye():**
> The eye() function creates an identity matrix.
* **Magic Square:**
> A magic square is a square that produces the same sum, when its elements are added row-wise, column-wise or diagonally. The magic() function creates a magic square array. It takes a singular argument that gives the size of the square. The argument must be a scalar greater than or equal to 3.
* **Cell Arrays:**
> Cell arrays are arrays of indexed cells where each cell can store an array of a different dimensions and data types. The cell function is used for creating a cell array.

*An example code is given below:**
```Matlab
   c = cell(2, 5);
   c = {'Red', 'Blue', 'Green', 'Yellow', 'White'; 1 2 3 4 5}
   %{
   Output: 
     c = 
       {
          [1,1] = Red
          [2,1] =  1
          [1,2] = Blue
          [2,2] =  2
          [1,3] = Green
          [2,3] =  3
          [1,4] = Yellow
          [2,4] =  4
          [1,5] = White
          [2,5] =  5
        }
   %}
```

### :eight_pointed_black_star:Structures:eight_pointed_black_star: 
A structure array is a data type that groups related data using data containers called fields. Each field can contain any type of data. Access data in a structure using dot notation of the form structName.fieldName. 
*When we have data to put into a new structure, create the structure using dot notation to name its fields one at a time. An example code is given below:
```Matlab
   s = struct          % Create a structure

   s.a = 1;
   s.b = {'A','B','C'}     % Putting data into a new structure using dot notation

  %{
    s = struct with fields:
      a: 1
      b: {'A'  'B'  'C'}
  %}
```
### :eight_pointed_black_star:Libraries:eight_pointed_black_star: 


* **Custom Libraries**
> A block library is a collection of blocks that you can use in a Simulink® model. We can create instances of blocks from built-in Simulink libraries, and we can make custom libraries for instances of blocks that you create. 
```Matlab
function blkStruct = slblocks
% This function specifies that the library 'mylib'
% should appear in the Library Browser with the 
% name 'My Library'

    Browser.Library = 'mylib';
    % 'mylib' is the name of the library

    Browser.Name = 'My Library';
    % 'My Library' is the library name that appears
    % in the Library Browser

    blkStruct.Browser = Browser;
```

* **C Libraries**
> A shared library is a collection of functions dynamically loaded by an application at run time. This MATLAB interface supports libraries containing functions defined in C header files. The Syntax we use to load a library are: `loadlibrary(libname)` , `loadlibrary(libname,hfile)` etc.
To display functions in a library we use the following code:
```Matlab
  libfunctions('libsample')  % functions of library  <libsample>
```

***

# Programming Paradigms:
Functional Programming | Imperative Programming | Procedural Programming | Object-Oriented Programming 
----------|----------|---------|---------

### :infinity:Functional Programming:infinity: 
Functional programming is a programming paradigm where programs are constructed by applying and composing functions. It is a declarative programming paradigm in which function definitions are trees of expressions that map values to other values, rather than a sequence of imperative statements which update the running state of the program. In functional programming, functions are treated as first-class citizens, meaning that they can be bound to names (including local identifiers), passed as arguments, and returned from other functions, just as any other data type can. This allows programs to be written in a declarative and composable style, where small functions are combined in a modular manner.

### :infinity:Imperative Programming:infinity:
imperative programming is a programming paradigm that uses statements that change a program's state. In much the same way that the imperative mood in natural languages expresses commands, an imperative program consists of commands for the computer to perform. Imperative programming focuses on describing how a program operates. The term is often used in contrast to declarative programming, which focuses on what the program should accomplish without specifying how the program should achieve the result.

### :infinity:Procedural Programming:infinity:
Procedural programming is a programming paradigm, derived from imperative programming,  based on the concept of the procedure call. Procedures (a type of routine or subroutine) simply contain a series of computational steps to be carried out. Any given procedure might be called at any point during a program's execution, including by other procedures or itself.


### :infinity:Object-Oriented Programming:infinity:
Object-oriented programming (OOP) is a programming paradigm based on the concept of "objects", which can contain data and code: data in the form of fields (often known as attributes or properties), and code, in the form of procedures (often known as methods).



***

# Under the Hood:

### :diamonds:Scripting and interpreted language:diamonds:
MATLAB (an abbreviation of "MATrix LABoratory") is a proprietary multi-paradigm programming language and numeric computing environment developed by MathWorks. MATLAB is a scripting language, with core functions pre-compiled as mex files, so no need to run a compiler. Matlab was not designed as a programming language for generic tasks. It was designed for a very specific tasks, especially matrix/scalar operations.

Matlab is an interpreted language. So in most cases there is no persistent intermediate form. However, there is an encrypted intermediate form called pcode and there are also the MATLAB compiler and MATLAB coder which delivers code in other high level languages such as C.

### :diamonds:Memory:diamonds:
When Matlab is idle it uses at least 40% of the computers memory. Memory requirements differ for MATLAB data types. We might be able to reduce the amount of memory used by your code by learning how MATLAB treats various data types.

* Memory allocation
1. **Arrays**
> When you assign a numeric or character array to a variable, MATLAB allocates a contiguous block of memory and stores the array data in that block. MATLAB also stores information about the array data, such as its class and dimensions, in a small, separate block of memory called a header.

2. **Structure and Cell Arrays**
> While numeric arrays must be stored in a contiguous block of memory, structures and cell arrays can be stored in noncontiguous blocks. For structures and cell arrays, MATLAB creates a header not only for the array, but also for each field of the structure or each cell of the cell array. Therefore, the amount of memory required to store a structure or cell array depends not only on how much data it holds, but also on how it is constructed.

* Memory management 
When a MEX function returns control to MATLAB®, it returns the results of its computations in the output arguments—the mxArrays contained in the left-side arguments plhs[]. These arrays must have a temporary scope, so do not pass arrays created with the mexMakeArrayPersistent function in plhs. MATLAB destroys any mxArray created by the MEX function that is not in plhs. MATLAB also frees any memory that was allocated in the MEX function using the `mxCalloc`, `mxMalloc`, or `mxRealloc` functions.

Any misconstructed arrays left over at the end of a binary MEX file execution have the potential to cause memory errors. MathWorks recommends that MEX functions destroy their own temporary arrays and free their own dynamically allocated memory. It is more efficient to perform this cleanup in the source MEX file than to rely on the automatic mechanism.

### :diamonds:Pros and Cons:diamonds:

* **Pros**
1. Matlab is really great for statistical analysis.
2. It is easy to visualize the code being written into matlab.
3. It's easy to learn and use and has an user friendly library
4. The codes are easy to debug in the matlab environment.
5. Able to plot both 2d and 3d graphs with well labeled data.
6. Performing mathematical operations on functions that also have functions nested within them.

* **Cons**
1. Matlab needs to be more compatible with different programs.
2. Matlab is slow and crashes a lot.
3. Because MATLAB is more of a mathematics and engineering help software, we cannot write a ton of in-depth code using it.
4. It makes the system slow and takes up lot of resources.
5. It is not accessible for unlimited and that's why it is not accessible like other language.
6. Matlab takes up lot of memory. When Matlab is idle it uses at least 40% of the computers memory.