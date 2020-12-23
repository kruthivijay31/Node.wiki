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
### Variable environment or Local environment 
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

### Scope chain 
- check the current variable/local environment if not found checks the immediate parent environment 
- lexical scope - compilation time we can determine just by looking at the code what is available in this scope

```js
let globalVariable = 3; 
function one(){
    console.log(globalVariable);
    let one = 1;
}

function two(){
    let two = 2;
    one();
}
```

### function lexical environment - closure
- Function inside an other function. Goes up the scope chain 
- lexical environment === [[scope]]

```js
let parent = 0;
function multiple(a) {
    console.log(parent)
    let outerParent = 1;
    return function multiply(b) {
        console.log(outerParent)
        let innerParent = 2;
        return function mul(c) {
            console.log(innerParent, outerParent)
            let me = 3;
            return a*b*c;
        }
    }
}

console.log(multiple(1)(2)(3))
```

### unique or unpredictable features
- use strict to avoid the creation of global variable down the scope chain if one is not declared 
- In the below example even though hello is not declared, the JS engine check the global environment and creates  hello since it can't find one.

```js
function name() {
    hello = "me";
    return hello;
}

console.log(name()) // me
/* with use strict - Uncaught ReferenceError: hello1 is not defined*/

let you = function me(){
    console.log("you me")
}

you(); // you me
me(); // Uncaught ReferenceError: me is not defined
```

### function scope vs block scope 
- scope is what variables we can access
- JS uses function scope - if a variable is declared inside a function then it can't be accessed outside
- block scope e.g. if, for, variables are scoped inside the blocks
- let and const uses block scope

```js
if(1>0) {
    var s = 1
    const ss = 1
    let sss = 1
}

s // 1
ss // Uncaught ReferenceError: ss is not defined
sss // Uncaught ReferenceError: sss is not defined
```
### global variables 
- memory leak
- variable collision - other modules variables can have the same name and replace or overwritten
- How to avoid the global variable issue - IIFE 
- IIFE - immediately executes the function and creates functional scope. Adds private data to a function
- In the below example script is the only one variable added to the global space hence reducing the pollution
- Now we solve the global variable collision issue using modules
- e.g. jquery provides $ or jquery in the global space which can be accessed using window i.e. window.$

```js
/* anonymous function expression */
var script = (function(){
    function a() {
        return "hello"
    }

    function b() {
        return "hi"
    }
    return {
        a: a,
    }
})();

script.a() // hello
script.b() // hi

/* when we click on h1 the tag disappears */
var script = (function(ooo){
    ooo('h1').click(function(){
        $('h1').hide();
    })
    return {
       
    }
})(jquery);
```
### this keyword 
- who called me i.e. whichever obj called the method is this
- in JS this keyword defaults to window object if nothing is on the left side of the method call then its window e.g. print(), obj.print()
- this is the object that the function is the property of i.e obj.func(this) where this is obj
- in the browser console this refers to the window obj
- if a function is defined in global EC then the function is a property of window and this refers to the window
```js
function a() {
    console.log(this) // window in browser console
}

function a() {
    'use strict'
    console.log(this) // undefined
}

const obj = {
    name: 'Kruthi',
    // printName: function() {
    //     return this.name; // -> obj.name where this is obj
    // }
    printName() {
        return this.name;
    },
    printNameAgain() {
        // return this.name + 'is a developer';
        return this.printName() + 'is a developer';
    }
}

obj.printName() // Kruthi
```

#### Why this
- this keyword gives methods access to their object so that method can use other properties and methods of the object
- Execute the same code for the multiple objects
```js
function printname() {
    console.log(this.name);
}

const name = 'Parent'
const obj1 = {
    name: 'Kruthi',
    printName: printName
}

const obj1 = {
    name: 'Venkatesh',
    printName: printName
}

printname() // window.printname ->  Parent
obj1.printName() // Kruthi
obj2.printName() // Venkatesh
```
### Dynamic scope vs lexical scope 
- JS everything is lexical scope i.e. data available + variables/resources is determined by where the function is defined
- Not from where the function is called  - dynamic scope
```js
const a = function() {
    console.log('a', this); // a Window {window: Window, self: Window, document: document, name: "", location: Location, …}
    const b = function() {
        console.log('b', this); // b Window {window: Window, self: Window, document: document, name: "", location: Location, …}
        const c = {
            h1: function() {
                console.log('c', this); // c {h1: ƒ}
            }
        }
        c.h1()
    }
    b() 
}
a()

const obj1 = {
    name: 'Kruthi',
    printName() {
        console.log('printName' + this) // printName {name: "Kruthi", printName: ƒ}
        var print = function() {
            console.log('print', this) // print Window {window: Window, self: Window, document: document, name: "", location: Location, …}
        }
        print()
    } 
}
```

#### THIS issue
- how do you solve THIS issue i.e. dynamic scope where the function is called determines the resources available to that function
- which creates confusion and uncertainty
- ES6 introduces arrow functions to solve this issue i.e. arrow functions are lexically bound and has lexical THIS behavior
- before arrow functions bind was used to solve this issue
```js
const obj1 = {
    name: 'Kruthi',
    printName() {
        console.log('printName' + this) // printName {name: "Kruthi", printName: ƒ}
        var print = () => {
            console.log('print', this) // print {name: "Kruthi", printName: ƒ}
        }
        print()
        // return print.bind(this) -> obj1.printName()()
        // using var self = this and using self instead of this also was used to solve the global this issue
    } 
}
```
### Call, apply, and bind 
- used to manipulate THIS keyword

#### CALL 
- borrow the methods from other obj
- call is used to call a function by default a.call() === a() then why its used - its used to borrow the methods from other objects e.g
- obj1.method.call(obj2) - obj2 is now bound to call the method which is defined in obj1
- obj1.method.call(obj2, param1, param2) - obj2 is now bound to call the method which is defined in obj1 and pass the params

#### APPLY 
- borrow the methods from other obj
- apply same as call a.apply() === a()
- only differnce between call and apply is how we pass the parameters i.e. in apply we pass array
- obj1.method.apply(obj2) - obj2 is now bound to call the method which is defined in obj1
- obj1.method.apply(obj2, [param1, param2]) - obj2 is now bound to call the method which is defined in obj1 and pass the array of params

#### BIND 
- used to call function later with the required context
- instead of immediately running the function like call and apply, bind returns a new function with context and resources
- var bindReturnedFuncition = obj1.method.bind(obj2, param1, param2) - obj2 is now bound to call the method which is defined in obj1 and pass the params similar to call
- bindReturnedFuncition - has the context which can be used later

```js
/* function currying using bind */

const multiply = (a,b) => {
    return a*b;
}

let multiplyByTwo = multiply.bind(this, 2);

console.log(multiplyByTwo(4))

/* this examles */
const a = {
    name: 'Kruthi',
    printName() {
        console.log(this)
    }
}

const b = {
    name: 'Kruthi',
    printName() {
        return function() {console.log(this)}
    }
}

const c =  {
    name: 'Kruthi',
    printName() {
        return () => console.log(this)
    }
}

a.printName() // {name: "Kruthi", printName: ƒ}
b.printName()() // window
c.printName()() // () => console.log(this) // {name: "Kruthi", printName: ƒ}
```
### context vs scope 
- what variable access and the environment - scope - visibility of variable what can I access
- context is determined by how a function is involved in what context */

### Types
- Number, Boolean, undefined, null, symbol, string, and object
- arrays and functions are objects
- Primitive - all types other than objects. Represents only one value
- Reference - non-primitive
- builtin objects - https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects
- Since array type is an object in order to check array type use Array.isArray([1,2,3])
- Pass by value - primitive type. copy the value and creates new memory map
- Pass by reference - memory pointer - object and array.

```js
typeof null; // object
typeof 1; // number
typeof 'string'; // string
typeof undefined; // undefined
typeof true; // boolean
typeof Symbol('me'); // symbol
typeof {}; // object
typeof []// object
typeof function(){} // function
```
```js
/* pass by value example */
let a = 1;
let b = a;
++b
console.log(a, b) // 1, 2

/* pass by reference example */
let obj1 = {
    name: 'Kruthi'
}

let obj2 = obj1;

obj2.name = 'new'

console.log(obj1.name); // new

let arr = [1,2,3,4];
let arr1 = arr;
arr1.push(5);
console.log(arr) // [1,2,3,4,5]

/* to avoid changing of arr or obj - shallow copy only first layer is cloned */

let arr2 = [].concat(arr) // creates new array
arr2.push(5);
console.log(arr) // [1,2,3,4] 
console.log(arr2) // [1,2,3,4,5]

let obj1 = {
    name: 'Kruthi'
}

let obj2 = Object.assign({}, obj1);
let obj3 = {...obj1}; // same as above but using spread operator

obj2.name = 'new'

console.log(obj1.name); // Kruthi

/* shallow clone example */

let obj = {
    a: 'a',
    b: 'b',
    c: {
        shallow: "cloning"
    }
}

let obj1 = {...obj}
obj1.a = 'something'
console.log(obj.a) // a
obj1.c.shallow = 'change cloned value'
console.log(obj) // {a:a, b:b, c: {shallow: change cloned value}}

/* in the above example only first level of obj was copied into new location and 
shallow obj in the c still had memory pointing to old reference */

/* deep cloning using JSON stringify and parse 
- performance may be affected due to time required to convert to string then parse to create new obj
*/

let deepCloning = JSON.parse(JSON.stringify(obj))
console.log(JSON.stringify(obj)) // {"a":"a","b":"b","c":{"shallow":"cloning"}}
console.log(JSON.parse(JSON.stringify(obj))) // {a:a, b:b, c: {shallow: cloning}}
```
### compare 2 objects pointing to difference memory locations 
- https://stackoverflow.com/questions/1068834/object-comparison-in-javascript 
- https://www.ecma-international.org/ecma-262/5.1/#sec-11.9.3
- https://dorey.github.io/JavaScript-Equality-Table/
- https://developer.mozilla.org/en-US/docs/Web/JavaScript/Equality_comparisons_and_sameness
```js
obj.toString() === obj1.toString() // true
```

### Type coersion 
- JS will convert one of the values to the other type implicitly with == e.g. 1 == '1' -> true
- Avoid type coersion using ===
- in statements type coersion happens if(1) -> true, if(0) -> false

- Dynamic type language - JS, python, perl e.g. var i = 0 - type checking done during runtime
- static type language - java, c++ e.g int a = 1 

- Static type pros - type check at compile time. Self-documented and early error detection
- IDEs can auto-complete the types, fewer bugs it fails in compile time.
- con - Time to learn, add an extra layer of complexity, unit tests may be ignored, slower dev process - type error

- Typescript - adds one more layer to JS to make it static type

- Weak type - JS is weak type i.e. var a = 'hello'; a += 35; => hello35
- Strong type - python var a = 'hello'; a += 35; => error

when to add type checking - we have time to learn and bigger project

- Typescript - microsoft - has its own compiler. Superset of JS. TS -> TS compiler -> JS
- ReasonML - facebook - whole different lang.
- Elm - own lang and has its own compiler
- flow - facebook - static type checker ->  babel -> JS
// @flow - checks types and then passed to babel to transpile it to JS readable by browsers

### Function vs Objects
- Functions when invoked -> we get this and arguments
- are objects with code that can be invoked with ()
- has properties -> bind, call and apply, arguments, length, name, etc. but obj don't have these properties
- Name is optional -> anonymous function
- first class citizens - assigned to variable or obj (method), pass function as arg, return function
- Functions are a piece of data which can be passed around and this enables functional programming
- don't initialize functions inside loops as it will be initialized as long the loop exits instead initialize once and call inside loops

```js
function one() {
    return 1;
}
one(); // this
one.call();

const obj = {
    two() {
        return 2;
    }
}
obj.two(); // obj === this

// function constructor - creates function -> accepts parameters i.e. num and body of function i.e. return num 
const three = new Function('num', 'return num');

three(3);

/* Best practice */

function a() {
    return arg;
}

a() // reference error

function a(arg) { // parameter passed into the function arg is created as variable
    return arg;
}

a() // undefined

function a(arg=7) { // best practice is to have default value
    return arg;
}

a() // 7

/* 
- Higher order function
- functions that take function as parameter or return a function as value
- Why HOF
    - Keep code DRY 
*/

const auth = (verify) => {
    for(let i=0; i<verify; i++) {
        arr.push(i);
    }
    return true;
}
const loginStatement = (name) => {
    return 'login' + name;
}
const login = (person, fn) => {
    let arr = [];
    if(person.level === 'admin'){
        fn(10000);
    }else if (person.level === 'user') {
        fn(1000)
    }
    return loginStatement(person.name);
}

login({level: 'admin', name: 'Kruthi'}, auth);


const multiplyBy = (a) => {
    return a;
}

const multiplyByTwo = (a) => {
    return multiplyBy(2)*a;
}

const multiplyByTen = (a) => {
    return multiplyBy(10)*a;
}

multiplyByTwo(4);
multiplyByTen(4);

const multiplyBy = (a) => (b) => a*b

const multiplyByTwo = multiplyBy(2);
multiplyByTwo(4)
const multiplyByTen = multiplyBy(10);
multiplyByTen(4)
```

### Closures 
- Function inside the function has access to parent resources
- Combination of function and lexical scope (JS engine know what resource available based on where the function is written)
- Advantage - memory efficient and provides encapsulation

call stack
- a() with new variable environment with arguments and aAlias
- b() with new variable environment with arguments and bAlias
- c() with new variable environment with arguments and cAlias
Since c has access to b and b has access to a 
    -c remembers aAlias and bAlias
    -b remembers aAlias
when garabage collector comes to clean up after execution of a, or b or c. Since the closure is created these variables are not
removed instead left as is. Hence inner functions still have access to the variables in the outer environment

```js
const a = () => {
    let aAlias = 'a';
    return b => {
        let bAlias = 'b';
        return c => {
            let cAlias = 'c';
            return `${aAlias} > ${bAlias} > ${cAlias}`
        }
    }
}

console.log(a()()())
```
- uses a closure to remember the call
- setTimeout web API starts the timer for 4000 
- After 4000ms send the function to callback queue which the event loop will push to call stack once it's empty

```js
const callMe = () => {
    const call = "Hello you there";
    setTimeout(() => {console.log(call)}, 4000)
}

const callMe = () => {
    setTimeout(() => {console.log(call)}, 4000)
    const call = "Hello you there";
}

callMe() //Hello you there
```

- memory efficient example for closure 
- In the example below every time getArrayItem is called new array is created and after execution garbage collector will clean up
- In order to create array once and then use it everytime without polluting the global space we can use closure
```js
const getArrayItem = (index) => {
    const array = new Array(100).fill('HHHH');
    console.log('Array is created')
    return array[index];
}

getArrayItem(10); // Array is created HHH
getArrayItem(10); // Array is created HHH
getArrayItem(10); // Array is created HHH
getArrayItem(10); // Array is created HHH

const getArrayItemWithClosure = () => {
    const array = new Array(100).fill('HHHH');
    console.log('Array is created')
    return (i) => array[i];
}

const getClosureFunction = getArrayItemWithClosure(); // Array is created HHH
getClosureFunction(10); // Array is created HHH
getClosureFunction(10); // HHH
getClosureFunction(10); // HHH

/* example for encapsulation - closures */

const makeBoomBoomButton = () => {
    let time = 0;
    const timeElapsed = () => time++;
    const totalTime = () => time;
    const launch = () => {
        time = -1;
        return 'Bhoom';
    }
    setInterval(timeElapsed, 1000);
    return {
        launchRocket: launch,
        totalElapseTime: totalTime,
    }
}

const create = makeBoomBoomButton();

/* Singleton example using closure  - create only once instance of an obj*/
const singleton = () => {
    let instance;
    const createInstance = () => {
        const obj = new Object({})
        return obj;
    }
    const getInstance = () => {
        if (!instance) {
            instance = createInstance()
        }
        return instance;
    }
}

// const fun1 = (a) => {
//     const c = 1;
//     return (b) => {
//         console.log(c, a, b);
//     }
// }
// const innerFunction = fun1(2);
// innerFunction(4);
```
### Prototypal inheritance
- Efficient use of memory - Since most of the methods and properties are inherited reduces usage of memory
- Arrays and Functions are objects. Array and Function object get access to the method and properties of Object - prototypal inheritance
- How to access     
    - const arr = []; arr.__proto__ will give the list of methods and properties one chain higher i.e. Array[]
    - arr.__proto__.__proto__ will expose the constructor, methods and properties of parent i.e. Object
       
        null
          |
       Object{}
        ^   ^
        /   \
Array[]     Function()
*/
```js
/* Prototypal inheritance */

let bird = {
    name: 'Peeku',
    isLiving: true,
    sing: 'Koohoo Koohoo',
    eat() {
        return 'Grains';
    },
    drink() {
        if(this.isLiving) { 
            return 'Water';
        }
    }
}

let insect = {
    name: 'Eega',
    sing: 'Buzz',
    eat() {
        return 'rice';
    }
}

const insectDrinks = bird.drink.bind(insect)
console.log(insectDrinks()) // water - without if condition in bird to check if its living
console.log(insectDrinks()) // undefined - with if condition in bird isLiving is not set in insect

/* Add insect to prototype inheritance to get all the properties and methods from bird */

insect.__proto__ = bird;
insect.name // Eaga
insect.sing // Buzz
insect.eat() // rice
insect.drink() // Water - This method was not found then JS will go to next prototypal chain and check for drink method

bird.isPrototypeOf(insect) // true
insect.isPrototypeOf(bird) // false

for (let prop in insect) {
    if(insect.hasOwnProperty(prop)) {
        console.log(prop) // name, sing, eat
    }
    console.log(prop) // name, sing, eat, isLiving, drink
} 

/* __proto__ -> prototype of above parent or null */

const a = () => {

}

a.__proto__ // ƒ () { [native code] }
Function.prototype // ƒ () { [native code] }

a.__proto__.__proto__ // constructor: ƒ Object()hasOwnProperty: ƒ hasOwnProperty()isPrototypeOf: ƒ isPrototypeOf()propertyIsEnumerable: ƒ propertyIsEnumerable()toLocaleString: ƒ toLocaleString()toString: ƒ toString()valueOf: ƒ valueOf()__defineGetter__: ƒ __defineGetter__()__defineSetter__: ƒ __defineSetter__()__lookupGetter__: ƒ __lookupGetter__()__lookupSetter__: ƒ __lookupSetter__()get __proto__: ƒ __proto__()set __proto__: ƒ __proto__()
Object.prototype /// constructor: ƒ Object()hasOwnProperty: ƒ hasOwnProperty()isPrototypeOf: ƒ isPrototypeOf()propertyIsEnumerable: ƒ propertyIsEnumerable()toLocaleString: ƒ toLocaleString()toString: ƒ toString()valueOf: ƒ valueOf()__defineGetter__: ƒ __defineGetter__()__defineSetter__: ƒ __defineSetter__()__lookupGetter__: ƒ __lookupGetter__()__lookupSetter__: ƒ __lookupSetter__()get __proto__: ƒ __proto__()set __proto__: ƒ __proto__()

/* in the above example 
__proto__ -> Functions prototype
Functions __proto__ -> Object prototype
Object __proto__ -> null
*/

/* By default Array, Function and Object has built in methods and properties
- When we create array,function or object these built in properties and methods are available
- Any methods and properties that is not available is what we add in the form of variables and functions
*/

/* Don't use __proto__ for performance reasons */

let obj = {
    name: 'Kruthi'
}

let obj1 = Object.create(obj); // Object is a function with method create
console.log(obj.isPrototypeOf(obj1)) // true

/* 
Prototype is property on all functions
When we create a function prototype property is automatically added 
*/

function a() {

}

a.prototype // {constructor: f} - Constructor function starts with capital letter

typeof Object // "function"
typeof Object.prototype // "object" - base of Object
typeof Object.create // "function"

const a = {}
a.prototype // undefined
const arr = []
arr.prototype // undefined
const str = ''
str.prototype // undefined
```
- with arrow function VM9006:1 Uncaught TypeError: this.getFullYear is not a function 
- Since the arrow function is already scoped we can't use this. Hence use the regular function

```js
Date.prototype.lastYear = function() {
    return this.getFullYear() - 1;
} 

Array.prototype.map = function() {
    let arr = [];
    for (let i = 0; i < this.length;  i++) {
        arr.push((this[i] + 'NNNNNN'))
    }
    return arr;
}

console.log([1,2,3].map); // 1NNNNN. 2NNNNN, 3NNNNN
```
- Never modify the prototype properties or methods as they are globally used STDs You don't want to mess with this and your teammates ;-)

```js
/* Write bind using apply or call */
Function.prototype.bind = function (whoIsCallingMe) {
    const self = this;
    return function() {
        return self.apply(whoIsCallingMe, arguments)
    }
}

// obj.method.bind(obj1)
// obj.method.apply(obj1, [param])
// obj.method.call(obj1, param)
```

# Resource
- [JS - Stanford](https://web.stanford.edu/class/cs98si/)
- [How JS works in browser and node](https://medium.com/jspoint/how-javascript-works-in-browser-and-node-ab7d0d09ac2f#:~:text=js%20uses%20Google's%20V8%20engine,similar%20fashion%20as%20the%20browser.)
- [Factory and Module](https://www.theodinproject.com/courses/javascript/lessons/factory-functions-and-the-module-pattern)
- [Tail call optimization](https://hackernoon.com/es6-tail-call-optimization-43f545d2f68b) ------------ TODO
- [Trampoline and Tail](https://medium.com/@cukejianya/functional-js-trampolines-tails-88723b4da320) -------- TODO
- [CheatSheet](https://zerotomastery.io/cheatsheets/javascript-cheatsheet-the-advanced-concepts) ---- TODO