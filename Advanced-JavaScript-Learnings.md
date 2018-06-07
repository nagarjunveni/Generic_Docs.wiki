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
           foo = "test";
      }






