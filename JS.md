# JS
- Dynamic, OO, [single-threaded](https://dev.to/steelvoltage/if-javascript-is-single-threaded-how-is-it-asynchronous-56gd#:~:text=Javascript%20is%20a%20single%20threaded,times%20that%20can%20be%20harmful.) language, interpreted language(this depends on implementation as compiler are used now)
- The issue with synchronous - long-running tasks blocks the I/O. e.g. alert
- Since JavaScript is single-threaded, it has only one stack and one heap per process. Hence, if any other program wants to execute something, it has to wait until the previous program is completely executed. This thread is commonly known as the main thread or main execution thread.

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
  - Translate and read the file line by line on the fly
  - Quick (no need of compilation), natural fit (JS file from the server -> browser (client) and execute JS right away for a user to interact)
  - JS was used by browsers initially but this has a con i.e. it can be very slow when the same code is executed again and again line by line. 

- **Compiler** 
  - pre-translates ahead of time to language that can be understood by the machine (bytecode) and execute e.g. babel - Javascript compiler that takes your modern JS code and returns browser compatible JS (older JS code). Typescript - is a superset of Javascript that compiles down to Javascript.
  - The compiler may start slow due to translation but this helps with the issue that the interpreter has when the compiler compiles the repetitive code it replaces the code with the actual expected value and this is called optimization.

Since the interpreter is quick to start but takes time for execution without optimization and the compiler takes time to start but executes faster, the best of both the worlds were combined to form **JIT compiler**(Just in time)
> Byte code is not executable hence need an engine e.g. JS or VM e.g. JVM to run this bytecode

## JS runtime
- JS engine is part of the equation where the web browser is working in the background while the JS synchronous code is running. 
- Consists of the JS engine (call stack, memory heap), Web API, event loop, call back queue(message queue, or task queue.) 
- browsers come with JS engine + JS runtime 
- [Web API](https://developer.mozilla.org/en-US/docs/Web/API)
  - Apps send an HTTP request, listen to dom events, delay execution (setTimeout/setInterval), caching, DB storage on the browser.
  - window object in browser console will show all the web APIs that are available e.g. fetch (function to make HTTP calls), indexedDB is DB we can use on the browser, setTimeout, setInterval are provided by the browser.
  - The browser under the hood uses low-level languages such as c++ to execute these operations and these APIs are called web APIs which are async.
  - **Call back queue** - Once the web API completes execution e.g. setTimeout, data is put into the callback queue with a callback function, and the **event loop** keeps checking for call stack to get empty to push the call back function to stack for execution.
  - [Event Loop](https://youtu.be/8aGhZQkoFbQ), [loupe](http://latentflip.com/loupe/?code=ZnVuY3Rpb24gcHJpbnRIZWxsbygpIHsNCiAgICBjb25zb2xlLmxvZygnSGVsbG8gZnJvbSBiYXonKTsNCn0NCg0KZnVuY3Rpb24gYmF6KCkgew0KICAgIHNldFRpbWVvdXQocHJpbnRIZWxsbywgMzAwMCk7DQp9DQoNCmZ1bmN0aW9uIGJhcigpIHsNCiAgICBiYXooKTsNCn0NCg0KZnVuY3Rpb24gZm9vKCkgew0KICAgIGJhcigpOw0KfQ0KDQpmb28oKTs%3D!!!PGJ1dHRvbj5DbGljayBtZSE8L2J1dHRvbj4%3D)
```js
console.log("1");
setTimeout(() => {console.log("2")}, 1000);
console.log("3");
```
```
output: 1, 3, 2
```
```
callstack -> web API -> call back queue -> callstack
```
- Async - Run in the background and returns data once it's done. we have to provide a callback function. The responsibility of a callback function is to execute some JavaScript code in the main Javascript thread once Web API is done with its work.

### Memory Heap and Call Stack
- Part of JS runtime
- Memory heap - A place to store and write the info e.g. variables, objects, etc. Memory allocation. 
- Call stack - run and keep track of line by line execution. Where the code in its execution. FILO. Stores function and variables as the code execute.
  - Each entry in the stack is called a stack frame
```js
const num = 10; // allocate memory for num and assign the value 10
const str = "Kruthi"; // allocate memory for str and assign the value "Kruthi"

const obj = {
 "firstName": "Kruthi";
 "lastName": "V";
} // allocate memory for obj and assign the property values

// Call stack check on browser console using debugger
function calculate() {
 const sumTotal = 5+4;
 return sub(sumTotal);
}

function sub(num){
 return num - 2;
}

calculate();
```
> Stack overflow: e.g. stack overflows when the stack is overflowing e.g recursion function (calling function by itself).

> Garbage collection - Mark and sweep algorithm. From root mark/interlink objects and sweep the once that are not connected

> [Memory leak](https://developers.soundcloud.com/blog/garbage-collection-in-redux-applications)

- Infinite loop and pushing data to array causes memory leak as data is filling up the memory space
- Global variables can cause a memory leak
- Event listeners - add listeners and never remove them.
- [setInterval](https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/setInterval) - the objects inside the setInterval is never collected by the garbage collectors, we need to call clearInterval(ID)

### [Inline Caching and Hidden Classes](https://richardartoul.github.io/jekyll/update/2015/04/26/hidden-classes.html)

> Inline Caching

- Inline caching relies upon the observation that repeated calls to the same method tend to occur on the same type of object.
```js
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

```js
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

### [Optimization](https://github.com/petkaantonov/bluebird/wiki/Optimization-killers) - Avoid
- with
- delete
- eval
- arguments
- for in

### [WebAssembly](https://webassembly.org/)
- Standard binary executable format 
- Browsers don't have a format that is agreed upon for directly using machine code instead of all the JS engine process. WebAssembly can be that game-changer for the fastest compilation.

## JS expressions
- Every JavaScript expression has a result, but some expressions, such as the console.log function, return an empty result called undefined.

## Var, Let, Const
- Can't use **let** and **const** before initialization
- **Const** needs to be initialized and can't be re-assigned
- Let - block-scoped, can be only declared once, cannot be accessed using global properties global and window
- Variables declared using **var** are created before any code is executed in a process known as **hoisting**. Their initial value is **undefined**.
- ES6 - let and const

## Arrow functions
- ES6 syntax for functions
- Short and [this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)
```js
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

# Execution Context
- JS creates execution context, where the code is executed
- it can be created as part of a function or global context
- global() - global EC is the first one to be pushed on to the stack
- global EC provides global object(window) and this keyword
- this === window // true
- You can add variables and function to the global object - creation phase
- creation phase has a global object, this and hoisting
- Execute phase - is where the code is executed

```js
var a = 6;
console.log(window.a) // 6
```

# Lexical Environment
- Environment where the code exists e.g. global or function this helps the compiler to decide what access what.
- Every new function has its own environment
- lexical scope is where the data and functions are defined which determines what they can access.
- it's not about where the function is called, its about where the function is defined and what all this function can access.
- Global lexical environment is the first one

## Hoisting
- move the function and variable declaration to the top of the environment during compilation time
- hoisting is only for var and function
- At compile time JS parse through the code and assign memory for var and function
```js
/* let var and const example */
var teddy = 'bear';
let teddy = 'bear';
const teddy = 'bear';

console.log(teddy) 
var - undefined
let - Uncaught ReferenceError: teddy is not defined
const - Uncaught ReferenceError: Cannot access 'teddy' before initialization

// Function declaration
function sing() {
    console.log('ohh la la la')
}

// Function expression
var sing = function() {
    console.log('ohh la la la')
}

(function sing() {
    console.log('ohh la la la')
}) // Uncaught ReferenceError: sing is not defined


console.log(sing()) 
/* function declaration - ohh la la la
function expression - Uncaught TypeError: sing is not a function
*/

/* Example for hoisting */
/* creation phase => hoisting i.e. one = undefined 
the second line is ignored as one is already declared
the first time 1 is assigned and then it is overwritten by 2 hence the output 2
*/

var one = 1
var one = 2

console.log(one) // 2

a() // bye
function a(){
    console.log("hi");
}

function a(){
    console.log("bye");
}
/* Example ends */

/* Example begins */
function bigBrother(){
    function littleBrother() {
      return 'it is me!';
    }
    return littleBrother();
    function littleBrother() {
      return 'no me!';
    }
}

bigBrother(); // no me
/* Example ends */

/* Example begins */
var favFruit = "mango";

var fruitBlog = function() {
    console.log("Fav Fruit " + favFruit);
    var favFruit = "jack fruit"
    console.log("New Fav Fruit " + favFruit);
}

fruitBlog();
/* Fav Fruit undefined
New Fav Fruit jack fruit
WHY: Whenever a new execution context is created we go through creation and
execution phase again.
Global
creation phase
    - favFruit = undefined
    - fruitBlog = undefined
execution phase
    - favFruit = mango
    - fruitBlog = function()
    - run fruitBlog
    - new EC is created for fruitBlog
    - fruitBlog {
        creation
            favFruit = undefined
        execution
            log Fav Fruit undefined
            favFruit = jack fruit
            log - New Fav Fruit jack fruit 
    }
*/
/* Example ends */
```

## Hoisting Continued
- hoisting makes the environment unpredictable hence to avoid its use let or const
- when you change the 'var' to 'const' technically there is still hoisting happening. 
- That is why you get a reference error instead of looking at the global favFruit variable. 
- let and const hoist but you cannot access them before the actual declaration is evaluated at runtime. 
- So the engine says, "ya there is a favFruit variable here but you can't access it yet"

```js
// Function invocation/call/execution
functionName();

/* Function Expression 
- defined at run time i.e. when you execute the function
*/
const country = () => {
    console.log("India"); 
}

/* Function declaration
- defined at compile time
*/
function country() {
    console.log("India");
}

/* arguments is available when we create execution context for a function 
- its available only with function and not with () => 
*/

const country = () => {
    console.log(arguments); // Uncaught ReferenceError: arguments is not defined
}

const country = function() {
    console.log(arguments); //Arguments [callee: ƒ, Symbol(Symbol.iterator): ƒ]
}

/* why not use arguments and how this affects compiler optimization
- we can't use array method on the arguments as its {key1: value1, key2: value2}
- Array.from(arguments) => [value1, value2] or
- use spread operator ...args - gives the arguments in the form of array
*/

/* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/arguments */

function funName(...args) {
  console.log(args); // [1,2,3]
  console.log(args[0] + args[1] + args[2]) // 6
}

funName(1,2,3);

function funName(n1, n2, n3) {
    const arr = Array.from(arguments)
    console.log(arr); // [1,2,3]
    console.log(arr[0] + arr[1] + arr[2]) // 6
  }
  
funName(1,2,3);
```
### variable environment or local environment 
- inside execution context along with this and arguments there is a variable environment
- this environment stores the variables declared inside the function
```js
function one() {
    var isValid = false;
    two(); // New EC
}

function two() {
    var isValid;
}

var isValid = false;
one(); // New EC

/* call stack
two() -> isValid = undefined (local envi)
one() -> isValid = true (local envi)
global() -> isValid = false (global envi)
*/
```
# Resource
- [JS - Stanford](https://web.stanford.edu/class/cs98si/)
- [How JS works in browser and node](https://medium.com/jspoint/how-javascript-works-in-browser-and-node-ab7d0d09ac2f#:~:text=js%20uses%20Google's%20V8%20engine,similar%20fashion%20as%20the%20browser.)
- [Tail call optimization](https://hackernoon.com/es6-tail-call-optimization-43f545d2f68b) ------------ TODO
- [Trampoline and Tail](https://medium.com/@cukejianya/functional-js-trampolines-tails-88723b4da320) -------- TODO
- [CheatSheet](https://zerotomastery.io/cheatsheets/javascript-cheatsheet-the-advanced-concepts) ---- TODO