1. Event Delegation

JS event listeners fire not only on DOM element but on all its descendants. That is event listener attached to the parent element gets invoked even when you click on its children elements.
***

2. Event Bubbling

Events on an element will "bubble up" and also fire on all parents.
***

3.What is the difference between target and currentTarget

target --> The actual event that triggered the event
currentTarget --> The element which the listener is attched.

***
4. Object.seal()
* It makes the object non extensible.
* Existing properties cannot be deleted or configured.
* Object.isSealed() to determine whether an object is sealed

***
5.Object.freeze()
* It makes the object non extensible.
* Existing properties cannot be deleted or configured.
* It makes all the data properties read only.
* Object.isFrozen() to determine if an object is frozen

***
## Array Functions
1. delete a[1]  --> deleting array elements
2. pop() --> delete an element from end of the array
3. unshift() --> insert an element at the beginning of an array
4. shift() --> To shift all elements down to an index one lower than their current index.
5. join() -->  converts all the elements to strings and concates them.
6. reverse() --> Reverses the order of the elements of an array and returns the reversed array.
7. sort() --> Array.sort() sorts the elements of an array and returns the sorted array. (by default it considers alphabetical order)

      ex:-  
      a = [2,111,3];
      a.sort(function(a,b){return a-b})  // performs numerical order

8.concat()


Ex:- 
	var a = [1,2,3];
	a.concat(4, 5) // Returns [1,2,3,4,5]
	a.concat([4,5]); // Returns [1,2,3,4,5]
	a.concat([4,5],[6,7]) // Returns [1,2,3,4,5,6,7]
	a.concat(4, [5,[6,7]]) // Returns [1,2,3,4,5,[6,7]]

 concat() does not modify the array on which it is invoked.

9. slice()

* returns a slice, or sub array, of the specified array.
* Its two  arguments specify the start and end of the slice to be returned.
* When only one argument is specified, the returned array contains all the elements from the start position to the end of the array.
* This method does not modify the array on which it is invoked.

	Ex:-  var a = [1,2,3,4,5];
	          a.slice(0,3); // Returns [1,2,3]
	Note:- -1 specifies the last element in the array


10. splice() 

* A general purpose method for inserting or removing elements from an array.
* It modifies the array on which it is invoked.
* Ex:-  (removing elements)
* 	var a = [1,2,3,4,5,6,7,8];
* a.splice(4); // Returns [5,6,7,8]; a is [1,2,3,4]
* a.splice(1,2); // Returns [2,3]; a is [1,4]
* a.splice(1,1); // Returns [4]; a is [1]

Ex:- (inserting elements)
	var a = [1,2,3,4,5];
	a.splice(2,0,'a','b'); // Returns []; a is [1,2,'a','b',3,4,5]
                a.splice(2,2,[1,2],3); // Returns ['a','b']; a is [1,2,[1,2],3,3,4,5] 
***
## ECMAscript 5 methods

1. forEach()
* Iterates through an array, invoking a function you specify for each element.
* Ex:-
         var data = [1,2,3,4,5];
          var sum = 0;
         data.forEach(function(v,i,a){ sum = sum +value});

Does not provide a way to terminate iteration before all elements have been passed to the function.

2. map()
* Passes each element of the array on which it is invoked to the function we specify and returns an array containing the values returned by the function
* Ex:- 
	a = [1, 2, 3];
	b = a.map(function(x) { return x*x; }); // b is [1, 4, 9]

*  The function we pass to map() method should return a value

* this method does not modify the actual array on which it is invoked rather it returns a new array.

* The returned array will be sparse in the same way

* It will have the same length and the same missing elements.

3. filter()
* Returns an array containing  a subset of the elements on which it is invoked.
* The function that you pass to it should be either true or false
 
 a = [5, 4, 3, 2, 1];
 smallvalues = a.filter(function(x) { return x < 3 }); // [2, 1]

4. every() and some()
	The every() method is like the mathematical “for all”

a = [1,2,3,4,5];
a.every(function(x) { return x < 10; }) // => true: all values < 10.
a.every(function(x) { return x % 2 === 0; }) // => false: not all values even.	

a = [1,2,3,4,5];
a.some(function(x) { return x%2===0; }) // => true a has some even numbers.
a.some(isNaN) // => false: a has no non-numbers.

5. reduce() and reduceRight()
These methods combine the elements of an array, using the function you specify, to produce a single value

 Example:-
var a = [1,2,3,4,5]
var sum = a.reduce(function(x,y) { return x+y }, 0); // Sum of values
var product = a.reduce(function(x,y) { return x*y }, 1); // Product of values
var max = a.reduce(function(x,y) { return (x>y)?x:y; }); // Largest value

They take two arguments 
	1. function that performs the reducion operation
	2. An initial value to pass to the function

 reduceRight() works just like reduce(), except that it processes the array from highest index to lowest (right-to-left), rather than from lowest to highest.