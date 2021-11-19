## Introduction:

**Racket** is a general-purpose, multi-paradigm programming language based on the Scheme dialect of Lisp. It is designed as a platform for programming language design and implementation. The Racket platform provides an implementation of the Racket language. along with the **DrRacket** integrated development environment (IDE) written in Racket. The core Racket language is known for its extensive macro system which enables creating embedded and domain-specific languages, language constructs such as classes or modules, and separate dialects of Racket with different semantics. Racket includes both **bytecode** and **JIT** compilers. The bytecode compiler produces an internal bytecode format run by the Racket virtual machine, and the JIT compiler translates bytecode to machine code at runtime. This language pretty much different from other languages. The syntax and semantic are not like other object-oriented languages like ***JAVA***, ***Python***, ***JavaScript*** etc. 

***

# Syntax and Semantics:
Variables | Operators | Data Types | Comments 
----------|----------|---------|---------

### :bulb:Variables:bulb:
To declare a variable we don't have to mention a data type. We just have to use the keyword `define`. And to assign a value to the variable we just have to follow this format:-  `(define variable_Name <value>)`.
*An appropriate example is given below:-*

```Racket
(define name "unknown")

(define result 50)
```

### :bulb:Operators:bulb:

Racket also have operators like Arithmetic operators, Boolean operators, Numbers etc.

*Below some explanations are given about different operators:-*
 
* **Numbers**

type    |    Example    
--------------- | ---------------
Integer | 420
Binary | #b1101
Octal | #o234
Hexadecimal | #xFF02
Real | 3.25
Rational | 1/2
Complex | 1+2i

* **Arithmetic**

Operator    |    Explanation    
--------------- | ---------------
(+ 1 2) | Addition
(- 4 2) | Subtraction
(expt 2 3) | Exponential
(quotient 10 5) | Quotient
(remainder 7 3) | Remainder


* **Boolean**

Operator    |    Explanation    
--------------- | ---------------
True | #t
False | #f

*An example code of operators is given below :-*
```Racket
(+ 1 3) ; result 1+3=4

(not #t) ; =>#f means false

```
 
### :bulb:Data Types:bulb:

In racket there are couple of Built-In Data types. From those we are going to describe some of the most used and important data types.
* **Strings:**

> A string is a fixed-length array of characters. It prints using double quotes, where double quote and backslash characters within the string are escaped with backslashes. Other common string escapes are supported, including \n for a linefeed, \r for a carriage return, octal escapes using \ followed by up to three octal digits, and hexadecimal escapes with \u (up to four digits). Unprintable characters in a string are normally shown with \u when the string is printed. We can also connect two strings using **append**.

*An example code is given below :-*
```Racket
"Apple" ; Output= Apple

(display " \"Hello\" world")  ; Output= "Hello" world

(string-append "Hello " "world!") ; => "Hello world!"
```
* **Pairs & Lists:**

> A pair joins two arbitrary values. The cons procedure constructs pairs, and the car and cdr procedures extract the first and second elements of the pair, respectively. The pair? predicate recognizes pairs. Some pairs print by wrapping parentheses around the printed forms of the two pair elements, putting a **<'>** at the beginning and a . between the elements.
*An example code is given below :-*
```Racket
(cons 1 2)
'(1 . 2)

> (car (cons 1 2))
1

> (cdr (cons 1 2))
2

> (pair? (cons 1 2))
#t

```

* **Boolean:**

> *Racket* has two distinguished constants to represent ***boolean*** values: #t for true and #f for false. Uppercase #T and #F are parsed as the same values, but the lowercase forms are preferred. The `boolean?` procedure recognizes the two ***boolean*** constants. In the result of a test expression for ***if***, ***cond***, ***and***, ***or*** etc. However, any value other than `#f` counts as *true*.

*An example code is given below :-*
```Racket
> (= 2 (+ 1 1))
#t               ; true

> (boolean? #t)
#t               ; true

> (boolean? #f)
#f               ; false
```

### :bulb:Comments:bulb:

In general, you want to make your code as legible as possible. Because people have to understand your code, you should add comments in clear English to your code. In Racket you can do this using semicolons. Any text that appears after a semicolon on a line will be a comment and Racket will not evaluate that text. We use semi-colon `;` for single line comment and for block of comments we use hash `#|` `#|` . The comments can also be nested using hash.
1. Single line comment using `;`.
2. Block of comments using `#| ...Comments... #|`   

*An example code is given below :-*
```Racket
(define name "Jahid")  ; name = jahid (This is a comment)
#| the name variable 
  has the string "jahid" (This is a block of comments)
     #|
        This way comment can be nested.
     |#
|#

```

***

 # Data structures and Libraries:
Vectors | Hash Tables | Structure | Libraries 
----------|----------|---------|---------

### :label:Vectors:label:

A **vector** is an array of values, indexed by loca­tion and opti­mized for random access. Though vectors come in ***immutable*** and ***mutable*** vari­ants, the length of a vector is always fixed. A basic mutable vector can be made with vector.
1. Values are retrieved with `vector-ref.`
2. values are changed with `vector-set.`
*Another special thing is that Vectors and lists can be mutu­ally converted with `vector->list` and `list->vector`.*

*An example code is given below :-*
```Racket
(define vec (vector 'sym "str" 42))
vec                         ; '#(sym "str" 42)
(vector-ref vec 0)          ; 'sym
(vector-ref vec 1)          ; "str"
(vector-ref vec 2)          ; 42
(vector-set! vec 0 'foo)
(vector-set! vec 1 "bar")
vec                         ; '#(foo "bar" 42)
(vector-set! vec 1 25)
vec                         ; '#(foo 25 42)

```

### :label:Hash Tables:label:

A **hash table** is a mapping of keys to values, which can them­selves be any data type. A hash table can be **mutable** —meaning, values can be added, deleted, or updated. And hash table can also be **immutable** . An immutable hash table is created with `hash` and A mutable hash table is created with `make-hash`, and then can be changed with `hash-set`.
1. Hash values can be retrieved with hash-ref.
2. Mutable hash table created using `make-hash`.
3. Immutable hash table created using `hash`.
4. Hash table changed using `hash-set`.

*An example code is given below :-*
```Racket
(define mht (make-hash))
(hash-set! mht 'foo "bar")
(hash-ref mht 'foo)          ; "bar"
(hash-set! mht 'foo 42)
(hash-ref mht 'foo)          ; 42

```

### :label:Structures:label:

A struc­ture type is a user-defined data struc­ture with an arbi­trary number of fields. Like a hash table, a struc­ture type allows access to its fields by name. The `struct` form defines the struc­ture type itself, and also manu­fac­tures a `pred­i­cate`, plus `getters` and, for mutable struc­ture types, `setters` for each field.
1. The getters and setters have read­able names.
2. The struc­ture type can have fields added to its defi­n­i­tion without changing existing refer­ences.

*An example code is given below :-*
```Racket
(struct style (color size weight))
(define s (style "red" 42 'bold))
s                                    ; (style "red" 42 'bold)
(style? s)                           ; #t
(style-color s)                      ; "red"
(set-style-color! s "blue")
(style-color s)                      ; "blue"
```

### :label:Libraries:label:
Every Racket source file begins with a #lang line The #lang line spec­i­fies what language should be used to inter­pret the source code in the file. There can be only one #lang line per source file. It’s always the first line of code. Most often, the simple #lang name nota­tion is used to invoke a language. We are going to describe two of the libraries which are very common in racket. The `#lang racket` and `#lang slideshow`.

* **#lang racket:**

> The #lang line that starts a Racket module declares the base language of the module. By “Racket,” we usually mean #lang followed by the base language racket or racket/base. The Racket distribution provides additional languages, including the following:
> 1. `typed/racket` it's like racket, but statically typed.
> 2. `frtime` this changes evaluation in an even more radical way to support reactive programming.
> 3. `scribble/base` this is a language, which looks more like Latex than Racket, for writing documentation.

* **#lang slideshow:**

> The slideshow module acts as a language that includes all of racket except for printable<%>, also pict-creating functions from pict and slide-composing functions from slideshow/base. This is mostly used for creating slide presentation.
> The main Slideshow function is slide, which adds a slide to the presentation with a given content. The slide function accepts any number of arguments.  For example, the “Hello World” presentation can be defined by the following module:

```Racket
#lang slideshow 
 
(slide
 (t "Hello World!"))

```
Various functions format paragraphs and generate bulleted items for lists. For example, item creates a bulleted paragraph that spans the middle two-third of the slide:

```Racket
#lang slideshow
 
(slide
 (item "If you want to create an example, you"
      "can always do something with" (bt "Hello World!"))

```

***

# Programming Paradigms:

Functional Programming | Object-Oriented | Imperative
----------|----------|---------

**Racket** is a general-purpose, multi-paradigm programming language based on the ***Scheme dialect of Lisp***. It is designed as a platform for programming language design and implementation.

### :beginner:Functional Programming:beginner:
**Racket** is what is called a ***functional programming language***. It treats functions, variables and numbers in a way very similar to math. Racket belongs to a cate­gory of languages—also including ***Scheme, Common Lisp, and Haskell***—that are asso­ci­ated with ***func­tional program­ming***. Func­tional program­ming is a style of program­ming where func­tions receive certain data as input, process only that data, and return a result.

* **First-Class:**
> Racket support the First-Class functions. To be a First-class functions it has to follow some properties. Like:- 
> 1. It can be named by a variable
> 2. It can be passed as an argument to a function
> 3. It can be returned as the result of a function
> 4. It can be stored as an element in a data structure. (e.g., a list); 

*An example code is given below:*
```Racket

;;;;;;;;;;;; Function can be named ;;;;;;;;;;

(define dbl (λ (x) (* 2 x)))
(define avg (λ (a b) (/ (+ a b) 2))))
(define pow
 (λ (base expt)
 (if (= expt 0)
 1
 (* base (pow base (- expt 1)))))) 

;;;;;;;;;; Here Functions can be Returned as Results from Other Functions;;;;;;;;	

(define make-linear-function
 (λ (a b) ; a and b are numbers
 (λ (x) (+ (* a x) b))))
(define 4x+7 (make-linear-function 4 7)) 

;;;;;;;;;;Functions passed as arguments ;;;;;;;;;;;

(define app-3-5 (λ (f) (f 3 5))
(define sub2 (λ (x y) (- x y)))
(app-3-5 sub2) 


```

* **Higher order**
> A higher order function is a function that gets a function as a argument. And Racket support Higher-Order Function. For example: mapping (`map`)

*An example code is given below:*

```Racket

(define (my-map f xs)
 (if (null? xs)
 null
 (cons (f (first xs))
 (my-map f (rest xs)))))

```

### :beginner:Object-Oriented:beginner:

**Racket** originated in the functional world of programming languages, it also is a ***full-fledged class-based, object-oriented programming language***. In Racket the class system allows a program to define a **new class (a derived class)** in terms of an **existing class (the superclass)** using `inheritance`, `overriding`, and `augmenting`. These three terms are explained below:

* **Inheritance:**
> An object of a derived class supports methods and instantiates fields declared by the derived class’s superclass, as well as methods and fields declared in the derived class expression.

* **Overriding:**
> Some methods declared in a superclass can be replaced in the derived class. References to the overridden method in the superclass use the implementation in the derived class.

* **Augmenting:**
> Some methods declared in a superclass can be merely extended in the derived class. The superclass method specifically delegates to the augmenting method in the derived class.

*An example code is given below:*

```Racket
(class object%
  (init size)                ; initialization argument
 
  (define current-size size) ; field
 
  (super-new)                ; superclass initialization
 
  (define/public (get-size)
    current-size)
 
  (define/public (grow amt)
    (set! current-size (+ amt current-size)))
 
  (define/public (eat other-fish)
    (grow (send other-fish get-size))))

```
### :beginner:Imperative:beginner:

 Like many functional programming languages ***Typed Racket***, also supports ***imperative programming*** with mutable state. ***Typed Racket*** additionally allows mutable variables, but do not use them.

* **Mutable Vectors:**
> The **Void** return type means that this function does not return any value. The basic operation for updating a mutable vector is given below: 
```Racket
(: vector-set! : (All (a) (Vectorof a) Integer a -> Void))
```
* **Mutable Structs:**
> There are also ***mutable structs***. These are defined by adding the #:mutable option to the struct definition. When we include the #:mutable option in a struct declaration, Typed Racket will generate additional functions for modifying the struct that can be used to update in place the x and y fields of the struct. An example code is given below:
```Racket
(define-struct Pt
  ([x : Real] [y : Real])
  #:mutable)

(: set-Pt-x! : Pt Real -> Void)
(: set-Pt-y! : Pt Real -> Void)

(: pt-move! : Pt Real Real -> Void) 
(define (pt-move! p dx dy)           ;; This function moves a point by the given offsets.
  (begin
    (set-Pt-x! p (+ (Pt-x p) dx))
    (set-Pt-y! p (+ (Pt-y p) dy))))

```

 
***

# Under the Hood:

Compile and Execution | Memory Management | Pros & Cons
----------|----------|---------

### :shield:Compile and Execution:shield:

Compiled code produced by raco make relies on Racket executables to provide run-time support to the compiled code. However, raco exe can package code together with its run-time support to form an executable, and raco distribute can package the executable into a distribution that works on other machines. *Running an executable produced by raco exe will not improve performance over raco make.*

The raco exe command embeds a module, from source or byte code, into a copy of the racket executable. he created executable invokes the embedded module on startup. The --gui flag causes the program to be embedded in a copy of the gracket executable. If the embedded module refers to other modules via require, then the other modules are also included in the embedding executable.

*For example, the command:*
` raco exe --gui hello.rkt ` produces either "hello.exe" (Windows), "hello.app" (Mac OS), or "hello" (Unix), which runs the same as running the "hello.rkt" module in gracket.

**Racket** is a general purpose, scripting language and it is a descendant of ***Lisp***. The language also comes with primitives, such as ***eventspaces*** and ***custodians***, which control resource management and enables the language to act like an operating system for loading and managing other programs.

### :shield:Memory Management:shield:

Racket uses both malloc and allocation functions provided by a garbage collector. Racket CGC uses a conservative garbage collector. This garbage collector normally only recognizes pointers to the beginning of allocated objects. Thus, a pointer into the middle of a GC-allocated string will normally not keep the string from being collected. The exception to this rule is that pointers saved on the stack or in registers may point to the middle of a collectable object. Thus, it is safe to loop over an array by incrementing a local pointer variable. 

The basic collector allocation functions are: 

* **scheme_malloc:**
> Allocates collectable memory that may contain pointers to collectable objects; for 3m, the memory must be an array of pointers 

* **scheme_malloc_atomic:** 
> Allocates collectable memory that does not contain pointers to collectable objects. If the memory does contain pointers, they are invisible to the collector and will not prevent an object from being collected.

* **scheme_malloc_tagged:**
> Allocates collectable memory that contains a mixture of pointers and atomic data. With the conservative collector, this function is the same as scheme_malloc, but on 3m, the type tag stored at the start of the block is used to determine the size and shape of the object for future garbage collection.


### :shield:Pros and Cons:shield:

* **Pros**

1. Racket is a modern functional programming language, a dialect of Lisp and Scheme, good for exploration of ideas and rapid prototyping.
2. Racket is ideal for LOP because of its macro system. Macros are indispensable for making languages because they make compiler-style code transformations easy. Racket's macro system is better than any other.
3. Racket has advanced linguistic support for creating process-like abstractions within the language.
4. Racket has delimited continuations. This gives enormous power in creating control abstractions. This too changes the way you architect systems.
5. It makes learning other, more popular, languages easier. Racket can reduce to any other language. 


* **Cons**

1. Like other language (Python, JAVA, JavaScript) it doesn't have a wide following and an immense community.
2. We have to use a lot of parenthesis. So, one can make error easily and it's hard to edit a program later.
3. Racket is not the fastest language as it could be. Other schemes/Lisps are quite a bit faster than Racket. 
4. It’s got a dedicated IDE, or requires a specialized setup in other editors.
5. Racket has a huge difference in Syntax and Semantics compared to other languages. And it also function pretty much differently than other languages.
 

***
