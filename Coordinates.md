# Window coordinates

The method **elem.getBoundingClientRect()** returns window coordinates for elem as an object with properties:

* top – Y-coordinate for the top element edge
* left – X-coordinate for the left element edge
* right – X-coordinate for the right element edge
* bottom – Y-coordinate for the bottom element edge

Note:- When we scroll the page, the element goes up or down, its window coordinates change. 

We can calculate the elements height and width as height=bottom-top and width=right-left respectively.