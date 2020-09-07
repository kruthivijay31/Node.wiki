# JS
- Dynamic, OO, [single-threaded](https://dev.to/steelvoltage/if-javascript-is-single-threaded-how-is-it-asynchronous-56gd#:~:text=Javascript%20is%20a%20single%20threaded,times%20that%20can%20be%20harmful.) language, interpreted language(this depends on implementation as compiler are used now)

## JS engine
- JS file -> JS engine -> translated to language that machine can understand (binary)
- JS engines - [ECMAScript Engines](https://en.wikipedia.org/wiki/List_of_ECMAScript_engines)
- V8 by google (2008)
- SpiderMonkey by Brendan Eich used by firefox today is the first JS engine.
- ECMAScript is the governing body of JS, JS engines need to conform to the standards defined by ECMAScript

### V8 Engine Working

```
JS file -> parsed(lexical analysis- breaks the code into tokens) -> create AST(abstract syntax tree) 
-> interpreter(called as ignition - spits bytecode, used by browser) -> Profiler(monitor - watches code for optimization) 
-> compiler(JIT, as app is running takes the code to optimize) 
-> optimized machine code(replaces parts of bytecode with machine code for faster execution)
```
> [AST explorer](https://astexplorer.net/)
- **Interpreter** 
  - Translate and read the file line by line on the fly (bytecode)
  - Quick (no need of compilation), natural fit (JS file from the server -> browser (client) and execute JS right away for a user to interact)
  - JS was used by browsers initially but this has a con i.e. it can be very slow when the same code is executed again and again in a loop 

- **Compiler** 
  - pre-translates ahead of time to language that can be understood by the machine (machine code) e.g. babel - Javascript compiler that takes your modern JS code and returns browser compatible JS (older JS code). Typescript - is a superset of Javascript that compiles down to Javascript.
  - The compiler may start slow due to translation but this helps with the issue that the interpreter has when the compiler compiles the repetitive code it replaces the code with the actual expected value and this is called optimization.

Since the interpreter is quick to start but takes time for execution without optimization and the compiler takes time to start but executes faster, the best of both the worlds were combined to form **JIT compiler**(Just in time)
> Byte code is not executable hence need an engine e.g. JS or VM e.g. JVM to run this bytecode

### [Inline Caching and Hidden Classes](https://richardartoul.github.io/jekyll/update/2015/04/26/hidden-classes.html)

> Inline Caching

- Inline caching relies upon the observation that repeated calls to the same method tend to occur on the same type of object.
```
const findUser = (user) => `${user.firstName}, ${user.lastName};

let userData = {
 "firstName": "Kruthi",
 "lastName": "V"
}
console.log(findUser(userData));
```
If the findUser is called again and again then the compiler replaces the userData with the data i.e. Kruthi, V instead of looking up for userData object every single time findUser is called.

> Hidden Classes

- Most Javascript interpreters use dictionary-like objects (hash function based) to store the location of object property values in memory. This structure makes retrieving the value of a property in Javascript more computationally expensive than it would be in a non-dynamic programming language like Java
- Since the use of dictionaries to find the location of object properties in memory is so inefficient, V8 uses a different method instead: hidden classes. Hidden classes work similarly to the fixed object layouts (classes) used in languages like Java, except they are created at runtime

```
function math(a,b){
 this.a = a;
 this.b = b;
}

const obj1 = new math(1,2);
const obj2 = new math(3,4);

obj1.x = 5;
obj1.y = 6;
obj2.y = 6;
obj2.x = 5;
```

> Optimization takeaways

- Always instantiate your object properties in the same order so that hidden classes, and subsequently optimized code, can be shared.
- Adding properties to an object after instantiation will force a hidden class change and slow down any methods that were optimized for the previously hidden class. Instead, assign all of an object’s properties in its constructor.
- Code that executes the same method repeatedly will run faster than code that executes many different methods only once (due to inline caching).

### [Optimization](https://github.com/petkaantonov/bluebird/wiki/Optimization-killers) 
- with
- delete
- eval
- arguments
- for in

## Var, Let, Const
- Can't use **let** and **const** before initialization
- **Const** needs to be initialized and can't be re-assigned
- Variables declared using **var** are created before any code is executed in a process known as **hoisting**. Their initial value is **undefined**.
- ES6 - let and const

## Arrow functions
- ES6 syntax for functions
- Short and [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)
```
const add = (a,b) => { return a + b; };
const add = (a,b) => a + b;
const add = a => a + 1;
const add = () => 1 + 1;
```

## This

## Call, apply, and bind

## Strict and non-strict mode

## Objects
- Group data 

