* In this class we implements complex_function interface.

* Complex function contains two functions - left, right and operator (one of the five below).
  The Complex function is complicated, because each function can be a ComplexFunction too.
  ComplexFunctions allow as to create complicated functions that contains arithmetic operations between different functions. 

*  You can find great explenation for composition here: [composition description](http://mathworld.wolfram.com/Composition.html)

 ## We have variety of functions we can apply on this Object:
1) **plus**(function func)- The specific Complex function is the left function, refer func as the right function and sets of the Operation to be Plus.

2) **mul**(function func) - The specific Complex function is the left function, refer func as the right function and sets of the Operation to be Mul.

3) **div**(function func) - The specific Complex function is the left function, refer func as the right function and sets of the Operation to be Div.


4) **max**(function func) - The specific Complex function is the left function, refer func as the right function and sets of the Operation to be Max.

5) **min**(function func) - The specific Complex function is the left function, refer func as the right function and sets of the Operation to be Min.

6) **getOp()** - returns the Operation.

7) **toString()** - returns the String value that represent the specific ComplexFunction form.

8) **equals**(Object other) - checks if the current Polynom is equal to the Other object and returns a boolean variable.
2 Functions (f1 and f2), will be equals if:
for every X between [-150,150]
f1.f(x) == f2.f(x).
Available deviation (Epsilon) = 0.00001.

9) **f**(double x) - returns the value of Y ComplexFunction while x is the input.

10) **initFromString**(String s) - returns a function whice being made from the input String.

11) **function copy()** - returns a deep copy of this ComplexFunction.

### ComplexFunction constructors

1. ComplexFunction(function left) - gets just function left as input, the consequence is the Operation will be nothing.

2. ComplexFunction(String op,function left,function right) - gets String as input.
 The Operation can be just one of the following operations: "max" / "min" / "comp" / "plus"/ "mul" "div" / "none".
 left function can't be null, right function can be (for example when the operation is none).

3. ComplexFunction(Operation op,function left,function right) - gets Operation, function left and function right.
the guidelines from the paragraph above also relevant here.
 
4. ComplexFunction(String str)- When receiving a String it will try to create a ComplexFunction with the given String.

 ##Good examples for complex functions:

* plus(div(+1.0x +1.0,mul(mul(+1.0x +3.0,+1.0x -2.0),+1.0x -4.0)),2.0)
* mul(div(x+1,x^3 - 3 x^2 -10x+24),2)
* plus(x,x)

@authors: Shahar Niknazar and Or Gamliel



![composite image](https://www.onlinemathlearning.com/image-files/xcomposite-functions.png.pagespeed.ic.mlmEWNrFkc.webp)