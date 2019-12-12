Our class represents a monomial shaped ax^b, where a is a real number and b is an integer (we assume b is positive).

For the exact definition you can enter:     [monom - wikipedia](https://en.wikipedia.org/wiki/Monomial)       

The constructing of an proper Monom is by entering coefficient and a power, or just a monomial shaped String.


Our class implements function and operations such as:

**construction** - special method that is used to initialize monomials. 
       The constructor is called when an object of a class is created.
       constructor fields: double coefficient; // a - real number
	            int power; // b - none negative number


Caution - **Two or more monomials can be added or subtracted only if they are LIKE TERMS.** 

          Like terms are terms that have exactly **the SAME variables and exponents** on those
           variables. The coefficients on like terms may be different. 

**Add**(Monom monomial) - adding the specific Monom with the input Monom,
                   To add two or more monomials that are like terms, add the coefficients; keep the
                   variables and exponents on the variables the same.

**Substract**(Monom monomial) - substructing the specific Monom from the input Monom,
                            To subtract two or more monomials that are like terms, subtract the coefficients;
                            keep the variables and exponents on the variables the same.

 **multiply** - first multiply the coefficients and then multiply the variables by adding the exponents.
 Note that when you multiply monomials with same base, you can add their exponents.


 **derivative** - The derivative measures the steepness of the graph of a function at some particular point on the graph.
for example: 
1) Derivative of constant will be zero.
2) Derivative of line (x) will be one
3) Derivative of constant*x^1 will be the constant.
4) Derivative of square (x^2) will be 2x.

**String toString()** - get string representation of an object; in our case - Monom.

**copy()** - returns monon which is a deep copy 
(so the copy isn't dependant on any earlier existing object that might ever change) of the current Monom.

**initFromString**(String str) - creating function m that Initialized a brand new monom from the given input String.

**isZero()** - checks if the Monom is the zero Monom and returns boolean variable.

**f(x)** - get x as input, calculate and returns the value of Y.

**equals**(Object other) - checks if specific Monom is equale to the input object, returns boolean variable.

@authors: Shahar Niknazar and Or Gamliel.

![](https://camo.githubusercontent.com/86561f45b7c81b67f9b01e3da69ce30c60a5d4f9/68747470733a2f2f6c6976652e737461746963666c69636b722e636f6d2f373135312f363536333031303831335f663538303361366434642e6a7067)