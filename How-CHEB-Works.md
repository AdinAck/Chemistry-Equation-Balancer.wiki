# Fundementals
CHEB will create a matrix representing a system of equations from the balancing equation.

For example:

Given the equation
```
H + O2 => H2O
```
We can represent the coefficients as letters like so:
```
xH + yO2 => zH2O
```
CHEB then creates the following equations:
```
x = 2z
2y = z
```
It makes these equations for each element on the left side of the equation.

It gets the numbers from the quantity of each element being multiplied by each coefficient.

So ```x = 2z``` comes from the fact that ```x``` is being multiplied to only 1 ```H``` while ```z``` is being multiplied to 2 ```H```'s, hence ```x = 2z```.

CHEB rewrites the equations like this:
```
x - 2z = 0
2y - z = 0
```
Which are represented as a matrix like this:
```
[[1, 0, -2],
 [0, 2, -1]]
```
Now that we have our system of equations, we can graph them.
Since these equations are linear, they make planes in a 3D coordinate system.
![](https://github.com/AdinAck/Wiki-Images/blob/main/CHEB/planes%20no%20vector.png?raw=true)
Now typically when given a set of linear equations, the first thing you would think of is to use the matrix to find the solution.

But as we can see from this graph... there are infinitely many solutions. Of course, we could have known that had we calculated the determinant of our matrix, and realized that it was 0.

But this graph can tell us something, look at the line that is created by the intersection of the planes.

What does that line represent?

Well as it turns out, that line represents the proportions of our coefficients in the balancing equation, which is exactly what we want to know.

So we want to find a vector that follows the line like this:
![](https://github.com/AdinAck/Wiki-Images/blob/main/CHEB/planes%20with%20vector.png?raw=true)
How can we find this vector? By calculating the **nullspace** of the matrix.

Luckily for me, sympy has a handy ```.nullspace()``` method which outputs the components of the n-dimensional nullspace vector.

This outputs ```[4, 1, 2]``` which are the correct coefficients for our equation.

So CHEB outputs ```4H + O2 => 2H2O```.