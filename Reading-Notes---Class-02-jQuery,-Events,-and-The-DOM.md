# JQUERY
- It is much more easier to access elements using JQuery's CSS style selectors than DOM queries.
- You can update the DOM tree and animate elements into and out of view, etc.
- You can also attach event listeners to selected elements

JQUERY is a JS file

A function called JQuery lets you find one or more elements on page and it creates an object called jQuery which holds reference => $() for shorthand for jQuery() / and it has one parameter which is a CSS style selector

$('li.hot').addClass('complete'); this line of code is adding new value to the class attribute

* In order to use jQuery you need to add the jQuery script (placed at the bottom) 

jQuery is just a JavaScript shortcut in essence. It is easy to use because it uses CSS selectors and it makes coding much simpler. 

jQuery object holds references to the elements in the DOM - it doesnt create a copy of them. It stores references to elements / caching a jQuery object stores a reference to it in a variable.

The ability to update all of the elements in the jQuery selection is known as implicit iteration. You can sue dot notation to list several methods at a time. Most methods used to update the jQuery selection can be chained

$(document) creates a jQuery object representing the page.  Use .ready() method to ready the page to run

.html () : this method gives every element int he matched set the same new content.
.text(): this method gives every element in the matched set the same new text content. 
.replaceWith(): replaces every element in a matched set with new content
.remove(): removes all of the elements in the matched set. 
.before: inserts content before the selected elements
.after(): inserts content after
.prepend(): inserts content inside the selected elements after the opening tag
.append(): this method inserts content inside the selected elements before the closing tags 
.each(): allows you to perform one or more statements on each ofr the items 




