*Q1* What are the common types of errors in numerical calculations and discuss their importance? 
		How can these errors be reduced?  Explain the terms 'overflow' and 'underflow'. 


*Q2*. 
x	   f(x)<br>
3	  27<br>
4	  64<br>
5.   125<br>
     		
a. Given the following table of function values, what is the central difference approximation for f'(4)?
b. Write a computer program to evaluate the second derivative of a function  $f(x) = sin⁡(x)+ln⁡(x+1)$ using the Richardson Extrapolation Approximation method.


*Q3*	Write a function for calculating the value $e^{x}$ function from their power-series expansion. The inputs of your program are x and n.


$e^{x}=\sum_{n=0}^{\infty } \frac{x^{n}}{n!}=1+\frac{x}{1!}+\frac{x^{2}}{2!}+\frac{x^{3}}{3!}\ldots$


Derive the general for the n-th term of this product expansion and write out the first 5 non-zero terms explicitly. The recurrence relation is the ratio of $n-th$ term and $(n+1)$-th term as $R=\frac{T_{n}}{T_{n+1}}$.


*Q4*	The Python code below contains intentional errors. Find and fix them so that the code correctly calculates the integral of $$f\left(x\right)=x^{2}+1$$ over the interval [0, 2] using n = 2 subintervals.

`
import numpy as np

def f(x)      <br>                 		 	
#İntegrali alınacak fonksiyon: f(x) = x^2 + 1     <br>
	return x^2 + 1<br>
def trapezoidal_rule(a, b, n)	<br>       	
#a: alt sınır, b: üst sınır, n: aralık sayısı<br>
   h = (b - a) / n<br>
   x = np.linspace(a, b, n + 1)<br>
   y = function(x) <br>
   integral = h/2 * y[0] + 2 * np.sum(y[1:-1]) + y[-1]   <br>   # Trapezoidal Rule<br>
   return integral		<br>		  
result = trapezoidal_rule(0, 2, 2) 		  <br>     # Test: [0, 2], n = 2<br>
print(Calculated Integral:, result) <br>

`



*Q5*	In celestial mechanics, determining the position of an orbiting body as a function of time requires solving Kepler’s Equation:


$\boldsymbol{f}\left(\boldsymbol{E}\right)$=$\boldsymbol{E}-\boldsymbol{e}\operatorname{\mathbf{sin}}{\left(\boldsymbol{E}\right)}-\boldsymbol{M}$=$0$ 
$\boldsymbol{f}\left(\boldsymbol{E}\right)=\boldsymbol{E}-\boldsymbol{e}\operatorname{\mathbf{sin}}{\left(\boldsymbol{E}\right)}-\boldsymbol{M}=0$

where E is the eccentric anomaly (the unknown root we want to find), e is the orbital eccentricity $0≤e<1$, M is the mean anomaly (proportional to time). 

Complete the Python code below using the Newton-Raphson method to find the eccentric anomaly E for a given mean anomaly M and eccentricity e. The Newton-Raphson update formula is given
by:  ${\ E}_{n+1}=E_{n}-\frac{f\left(E_{n}\right)}{f\prime \left(E_{n}\right)}$


#Parameters: - M: Mean anomaly (float) - e_test: Orbital eccentricity (float)
#- E_guess: Initial guess for the eccentric anomaly (float)
#- tol: Convergence tolerance (float   - max_iter: Maximum number of iterations (int)
#Returns:-E: The computed eccentric anomaly (root)-iterations: Number of iterations 

`
import numpy as np<br>
M = 1.0<br>
e = 0.5<br>

def kepler_function(E, M, e_test):<br>

___	#1: Write the function expression f(E)<br>

…

def kepler_derivative(E, e_test):    

___	#2: Write the derivative expression f'(E)
…

def solve_kepler_newton(M, e_test, E=1.0, tol=1e-7, max_iter=100):<br>
	for i in range(max_iter):<br>
		f = kepler_function(E, M, e_test)<br>
		df = kepler_derivative(E, e_test)<br>
___		#3: Implement the Newton-Raphson update step for E_new<br>
		E_new = ... <br>
        if np.abs(E_new - E) < tol: return E_new, i + 1: <br>#Check for convergence<br>
		E = E_new<br><br>
root, iters = solve_kepler_newton(M, e_test)

print( …                                  #print Root and # of iterations on screen 

`
 
