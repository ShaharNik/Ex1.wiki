* In this class we implements complex_function interface.

* Complex function contains two functions - left, right and operator (one of the five below).
  The Complex function is complicated, because each function can be a ComplexFunction too.
  ComplexFunctions allow as to create complicated functions the contains arithmetic operations between diffrent functions. 

*  You can find great explenation for composition here: [composition description](http://mathworld.wolfram.com/Composition.html)

 ## We have variety of functions we can apply on this Object:
1) plus(function func)- The specific Complex function is the left function, refer func as the right function and sets of the Operation to be Plus.

2) **mul**(function func) - The specific Complex function is the left function, refer func as the right function and sets of the Operation to be Mul.

3) **div**(function func) - The specific Complex function is the left function, refer func as the right function and sets of the Operation to be Div.


4) **max**(function func) - The specific Complex function is the left function, refer func as the right function and sets of the Operation to be Max.

5) **min**(function func) - The specific Complex function is the left function, refer func as the right function and sets of the Operation to be Min.

6) **getOp()** - returns the Operation.

7) **toString()** - returns the String value that represent the specific ComplexFunction form.

8) **equals**(Object other) - checks if the current Polynom is equal to the Other object and returns a boolean variable.

9) **f**(double x) - returns the value of Y ComplexFunction while x is the input.

10) **initFromString**(String s) - returns a function whice being made from the input String.

11) **function copy()** - returns a deep copy of this ComplexFunction.

### ComplexFunction constructors

1. ComplexFunction(function left) - gets just function left as input, the consequence is the Operation will be nothing.

2. ComplexFunction(String op,function left,function right) - gets String as input.
 The Operation can be just one of the following operations: "max" / "min" / "comp" / "plus"/ "mul" "div" / "none".
 if the operation is not NONE, both left and right should not be NULL, if its NONE, right can be NULL. left can never be 
 NULL.

3. ComplexFunction(Operation op,function left,function right) - Receiving a ENUM Operation, function left and function right, if the operation is not NONE, both left and right should not be NULL, if its NONE, right can be NULL. left can never be NULL.

4. ComplexFunction(String str)- When receiving a String it will try to create a ComplexFunction with the given String.




@authors: Shahar Niknazar and Or Gamliel



![composite image](https://www.onlinemathlearning.com/image-files/xcomposite-functions.png.pagespeed.ic.mlmEWNrFkc.webp)