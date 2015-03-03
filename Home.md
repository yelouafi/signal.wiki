Signal.js is functional(depending on the defs) reactive programming (FRP) library in Javascript

What is reactive programming
-----------------------------
Suppose you are inside a spreadsheet program, you select a cell, let's call it `C1`, then you enter this formula in `= A1 + B1`.  
We all know that if we change `A1` or `B1` then`C1` will automatically change to reflect the new sum of the new source cells values. 

This is a simple example of reactivity. The spreadsheet program automatically reacts to user inputs to keep values in different cells in sync.

Speaking of programming now, suppose we have this initial code
```javascript
var a = 10, 
    b = 12,
    c = a + b;
```
If, later you change the value of `a`, say `a = 22`, then you have to manually update `c` in order to ensure the `c == a + b` relation.  This is a simple example of non-reactivity.

Of course you can also write
```javascript
var c = function(a, b) { a + b };
```
