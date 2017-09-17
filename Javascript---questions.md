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




