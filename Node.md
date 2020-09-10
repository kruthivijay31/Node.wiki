# Node.js
- Node.js is a JS runtime built on chromes V8 JS engine
- Instead of **window** which is found on the browser to access APIs its **global** in node.js
- Server-side platform based on async I/O i.e. non-blocking. The worker thread take care of async tasks.
- Traditionally limited thread pool was used and each request used a thread. One had to wait for the thread to become free if there were no more threads in the pool. But with node.js, it uses the event-based callback on a single thread but hands off the additional blocking tasks to the worker thread to take care.

## Installation
- https://nodejs.org/en/

## Test
```
node -v
node
```
This will open the REPL(Read-Eval-Print-Loop) mode. Execute code as you write and a great playground.

## JS on Server

Client(browser) -> request -> server(input validation, authentication, business logic, db access etc) -> response(e.g. html, css, js, assets etc) -> client

Not only for the server-side, but node.js is also used to build tools and utilities 

### Callback
- https://nodejs.org/en/knowledge/getting-started/control-flow/what-are-callbacks/
### Error Conventions
- https://nodejs.org/en/knowledge/errors/what-are-the-error-conventions/
### Race Condition and Deadlock
- https://docs.microsoft.com/en-us/troubleshoot/dotnet/visual-basic/race-conditions-deadlocks