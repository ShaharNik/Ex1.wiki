# introduction
Our class represents a Polynom with several functions like: Add (monom to Polynom), multiply, Riemann's integral, derivative, substract, equality check, root finding.
Polynom implemented by set of Monomials using ArrayList as data stracture.

For the exact definition of Polynom by wikipedia: https://en.wikipedia.org/wiki/Polynomial 

## Polynom functions
1) isZero() -  checks if the  Polynom is equal to Zero, returns a boolean value.

2) area(double x0, double x1, double eps) - by Riemann integral
 returns the area between [x0, x1].

3) copy() - returns a function which is a deep copy of the specific Polynom.

4) derivative() - returns Polynom_able which is the derivative of the specific Polynom.

5) root(double x0, double x1, double eps) - returns  x value between [x0, x1] y should be epsilon tighted to 0.

6) iteretor() - will return the iterator of the collection.

7) multiply(Monom monomial) - Mulitply the specific Polynom by the input monom.

8) toString() - returns String value which describe the specific Polynom.

9) initFromString(String str) - returns a function shaped from the input String.

10) f(x) - gets x as input and returns the value of Y.

11) add(Polynom_able poly) - add the input Polynom_able to the specific Polynom.

12) add(Monom monomial) - add the input Monom to the specific Polynom.

13) substract(Polynom_able poly) - substructing the input Polynom_able from the specific Polynom.

14) multiply(Polynom_able poly) - Multiplying the given Polynom_able  by the specific Polynom.

15) equals(Object poly) - checks if the current Polynom is equal to the Other object, returns a boolean variable.


### valid and Invalid Polynom examples:

**valid:**
"7070-9+0-21" 
"-x^21-4x^0"
"32x^4+2.5x-5+23x+12x^4"
"9x^3+32x+87x^1-511x+3x^5+3x+8x"

**Invalid:**

  "12x^3.1"
 "-b5+ 3x^1"
"(8x^5)-4"
"35x-4()"
 "29x^-2"

 @authors: Shahar Niknazar and Or Gamliel.


![diffrences bitween monomials and polynomials](https://www.mathsisfun.com/algebra/images/polynomial-types.svg)
