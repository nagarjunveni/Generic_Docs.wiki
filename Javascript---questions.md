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
