### References

* pluralisight - author - Kyle Simpson: (Web performance workshop - pending) http://getify.me
* https://github.com/getify/You-Dont-Know-JS
* High performance javascript
* JavaScript Patterns
* developers.mozilla.org/en-US/docs/JavaScript
* https://github.com/rwldrn/idiomatic.js
* ecma-international.org
* ecmascript.org/doku.php?id=harmony:proposals

### Scope, Closures
1. Nested Scope
2. Hoisting
3. this
4. Closure

### Compiled vs Interpreted languange
* Compiled:  Compiles 4th lines before its running 3rd line
* Interpreted: Executes the scripts line by line with out caring the next lines of codes.

### Scoping
* JavaScript has only function scoping.
* Declaration and Initialization happens at different times even though written as a single statement
* JIT (Just In Time Compiler) - Ignores the function declaration if its never used any where.
* Non declared variable will be created in the global scope in **"non-strict"** mode and it throws an error in **"Strict"** mode
* undefined is not equals to undeclared (undefined implies the variable has been declared with undefined).
* functional parameters are deemed to be the local variables.

      function baz(foo){
           foo = "test"; //=> var foo = "test"
      }

* named function expressions

      var foo = function bar(){

      }

  1.  named functions can be referred from with in the function to achieve recursive functionality.
  2.  name will be used in debugging stack traces.
  3.  it is nice descriptive for naming a function

* catch (in try/catch statement) is a block scope (all the variables declared inside a catch are catch scoped).

* lexical scope and dynamic scope
   1. lexical scope means compile type scope. No more scope changes happens after the compiler completes with its lexical phase.
* Immediately invoked function expression (IIFE)
* let variables will not be hoisted.

### this
* Every function, while executing, has a reference to its current execution context, called this.
* 



