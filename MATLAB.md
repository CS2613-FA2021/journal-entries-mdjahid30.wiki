
# Introduction:
**MATLAB** is a programming language developed by ***MathWorks***. It started out as a ***matrix programming language*** where linear algebra programming was simple. It allows matrix manipulations; plotting of functions and data; implementation of algorithms. It can be run both under interactive sessions and as a batch job. MATLAB is a ***fourth-generation high-level programming language*** and interactive environment for numerical computation, visualization and programming.


***

# Syntax and Semantics:
Variables | Operators | Comments | Data Types 
----------|----------|---------|---------

### :comet:Variables:comet:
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
 
### :comet:Data Types:comet: 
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


### :comet:Operators:comet: 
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


### :comet:Comments:comet:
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

### :beginner:Functions:beginner: 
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

### :beginner:Arrays:beginner: 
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

### :beginner:Structures:beginner: 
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
### :beginner:Libraries:beginner: 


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

*An Example code is given below:*
```Matlab
% Minimum and Maximum example
min_and_max = @(x) [min(x), max(x)];
min_and_max([3 4 1 6 2])     ; result = 1   6

% Map
x = [3 4 1 6 2];
[extrema, indices] = map({x}, {@min, @max})  ; extrema = 1   6 and indices = 3   4
```
* Matlab also support Anonymous function. An example code is given below: 
```Matlab
fib = @(f, n) iif(n <= 2, 1, ...                      % First two numbers
                  true,   @() f(f, n-1) + f(f, n-2)); % All later numbers

fib(fib, 6)   % result = 8
```


### :infinity:Imperative Programming:infinity:
imperative programming is a programming paradigm that uses statements that change a program's state. In much the same way that the imperative mood in natural languages expresses commands, an imperative program consists of commands for the computer to perform. Imperative programming focuses on describing how a program operates. The term is often used in contrast to declarative programming, which focuses on what the program should accomplish without specifying how the program should achieve the result.

### :infinity:Procedural Programming:infinity:
Procedural programming is a programming paradigm, derived from imperative programming,  based on the concept of the procedure call. Procedures (a type of routine or subroutine) simply contain a series of computational steps to be carried out. Any given procedure might be called at any point during a program's execution, including by other procedures or itself.




### :infinity:Object-Oriented Programming:infinity:
Object-oriented programming (OOP) is a programming paradigm based on the concept of "objects", which can contain data and code: data in the form of fields (often known as attributes or properties), and code, in the form of procedures (often known as methods).

*An Example code is given below:*
```Matlab
% defining class to describe a censor array
classdef censor
    properties
        Wavelength %  wavelength of source
        Data       % sample censor data
        SampleRate % Sample rate (Hz)
    end
end
```
```Matlab
% Implementing Application-Specific Methods
function mag = [mags,fflip] = magfft(obj, zpt)
mag = zeros(obj.NumSamples, zpt); 
...
end

% Accessing Properties with Get and Set Methods
function NumSensors = get.NumSensors(obj)
NumSensors = size(obj.Data, 2);
end
```

***

# Under the Hood:

Interpreted Language | Usage in real world | Memory Management | Pros & Cons 
----------|----------|---------|---------

### :diamonds:Interpreted language:diamonds:
MATLAB (an abbreviation of "MATrix LABoratory") is a proprietary multi-paradigm programming language and numeric computing environment developed by MathWorks. MATLAB is a scripting language, with core functions pre-compiled as mex files, so no need to run a compiler. Matlab was not designed as a programming language for generic tasks. It was designed for a very specific tasks, especially matrix/scalar operations.

Matlab is an interpreted language. So in most cases there is no persistent intermediate form. However, there is an encrypted intermediate form called pcode and there are also the MATLAB compiler and MATLAB coder which delivers code in other high level languages such as C.

### :diamonds:Usage in Real World:diamonds:
Millions of engineers and scientists worldwide use MATLAB for a range of applications, in industry and academia, including deep learning and machine learning, signal processing and communications, image and video processing, control systems, test and measurement, computational finance, and computational biology. There are lot of real-life usage in matlab. Below we are going to discuss some of them:-

1. **Digital signal processing:**
> Digital signal processing is the usage of digital processing such as by computers or specialized digital signal processors to perform a range of signal processing operations. uses of Matlab products make it easy to use signal processing techniques to analyze time series data and also provides a unified workflow for the development of embedded systems and streaming applications.

2. **Wireless communications:**
> Wireless communication is a broad term used for connecting two devices using a wireless signal. Teams in wireless Engineering use Matlab too reduce development time, eliminate design problems early, and streamline testing and verification.

3. **Mechatronics:**
> Mechatronics is the technology combining electronics and mechanical engineering. Mechatronic systems require integrating mechanical, electrical, control, and embedded software subsystems. Uses of Matlab allows you to design and simulate all of this in a single environment.

4. **Image processing and computer vision:**
> Image processing is mainly focused on the processing of raw images and making them ready for other tasks such as computer vision. Computer vision, on the other hand, looks at images like the human eye. It involves understanding and predicting the visual output. Algorithm building is vital for image processing and computer vision. Uses of Matlab provides a comprehensive environment to analyze images and build algorithms.

5. **Robotics:**
> Robotics is an interdisciplinary field of science and engineering. It involves mechanical engineering, electronic engineering, and computer science to name a few to create robots or human-like machines. Robotics researchers and engineers use MATLAB to design and tune algorithms, model real-world systems, and automatically generate code – all from one software environment.

6. **Data Analytics:**
> Data Analytics is the process of studying data in order to gain insights. It is mostly done with the help of other software and tools. Engineering and IT people are using Matlab to build the Big Data Analytics Systems.

7. **Deep Learning:**
> Deep learning is a broader family of machine learning. Uses of Matlab is such that with just a few simple lines of coding one can build deep learning models without having to be an expert.



### :diamonds:Memory Management:diamonds:
When Matlab is idle it uses at least 40% of the computers memory. Memory requirements differ for MATLAB data types. We might be able to reduce the amount of memory used by your code by learning how MATLAB treats various data types.

* **Memory allocation**
1. **Arrays**
> When you assign a numeric or character array to a variable, MATLAB allocates a contiguous block of memory and stores the array data in that block. MATLAB also stores information about the array data, such as its class and dimensions, in a small, separate block of memory called a header.

2. **Structure and Cell Arrays**
> While numeric arrays must be stored in a contiguous block of memory, structures and cell arrays can be stored in noncontiguous blocks. For structures and cell arrays, MATLAB creates a header not only for the array, but also for each field of the structure or each cell of the cell array. Therefore, the amount of memory required to store a structure or cell array depends not only on how much data it holds, but also on how it is constructed.

* **Memory management** 
> When a MEX function returns control to MATLAB®, it returns the results of its computations in the output arguments—the mxArrays contained in the left-side arguments plhs[]. These arrays must have a temporary scope, so do not pass arrays created with the mexMakeArrayPersistent function in plhs. MATLAB destroys any mxArray created by the MEX function that is not in plhs. MATLAB also frees any memory that was allocated in the MEX function using the `mxCalloc`, `mxMalloc`, or `mxRealloc` functions.
> Any misconstructed arrays left over at the end of a binary MEX file execution have the potential to cause memory errors. MathWorks recommends that MEX functions destroy their own temporary arrays and free their own dynamically allocated memory. It is more efficient to perform this cleanup in the source MEX file than to rely on the automatic mechanism.

* **Memory management functions**
> A list of memomry management functions is listed below:
1. `clear` - Removes variables from memory.
2. `pack`  - Saves the existing variables to disk, and then reloads them contiguously.
3. `save`  - Selectively persists variables to disk.
4. `load`  - Reloads a data file saved with the save function.
5. `quit`  - Exits MATLAB and returns all allocated memory to the system.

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


***
