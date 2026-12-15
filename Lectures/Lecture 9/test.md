QUIZ-2

	 Using the Extended Trapezoidal Formula (ETF)  (or Extended Simpson’s Formula (ESF)) perform the following integral by dividing the region of integration into ten equally spaced intervals:
Integral of ( \int {(6x^{2}-e^{x})dx}  from 1.0 to 5.0
b) Write a computer program to implement this method for 100 intervals.
Extended (Compound) Trapezoidal Formula (ETF) for n intervals.
ETF=h\left(\frac{F\left(x0\right)}{2}+F\left(x1\right)+F\left(x2\right)+....+F\left(x\left[n-1\right]\right).+\frac{F\left(xn\right)}{2}\right)==I+n.\left(\frac{h^{3}}{12}\right).F’’+higherorderterms
where.   h = (b-a)/n ,       xi = a + i*h ,    for i = 0 to n
Extended Simpson’s Formula (ESF) for n(even) intervals
ESF=\left(\frac{h}{3}\right)(F\left(x0\right)+4F\left(x1\right)+2F\left(x2\right)+4F\left(x3\right)+2F\left(x\left[n-2\right]\right)+4F\left(x\left[n-1\right]\right)+F\left(x\left[n\right]\right)=I+\left(n/2\right)\left(\frac{h^{5}}{90}\right)F’’’’+higherorderterms
where h = (b-a)/n ,          xi = a + i*h , for i = 0 to n
 
	Write down the formulae representing the following methods for the numerical evolution of the displacement, y(t), of a body governed by a second-order differential equation
y’’\left(t\right)=-g
i. Simple Euler method
ii. Improved Euler method
iii. Euler-Cromer method

Write a computer program implementing methods for the above system and compare the results.

	a.  Write a Monte Carlo integration program to integrate the function f\left(x\right)={\left(1-x^{2}\right)}^{-1/2}   over the range x =-1 to x = 1.
b. Compare your computed result with the analytical result: π/2.
c. How many trials (n) are required to acheive an accuracy of three decimal places?

<img width="425" height="549" alt="image" src="https://github.com/user-attachments/assets/115c307d-88a2-454f-8c0e-4e9d004c2e35" />

