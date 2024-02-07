# Goal

The goal for this lab was to learn about Eulor's Method and create the method through colab to understand how to code a series and plot plots with the outputs

# Summary

In the beginning of the lab we first had a little lecture/refresh on taylor series and series in general, but then we got into Eulors Method and it basically gave us the basis for what we need to do for the lab itself. When we started the lab we first had a small function problem to do for a little refresher on function which is shown below. During the prelecture in the beginning of class we also had a brief explanation of Ordinary Differential Equation and we solved the equation  $\frac{dN}{dt} = - \frac{N}{\tau}$  from using separable Differential Equation. We then got into Eulors Method which is $N(t + Δt) ≈ N(t) + \frac{dN}{dt} \Delta t$ and implementing the taylor expansions derived from the first ODE which is all shown below in the Eulors Method section. We then used these answers to put in colab code and have it working as if its a Eulor's Method calculator. Once we had these functions working with correct values, we got into visualizing the data with configure the $dt$ variable and plotting each one of the $dt$ trials in one plot which is all shown below.  



# Background
The little function refresher was to find the mean and STD from random arrays:
``` python
def myfunc1(x):
  mean = np.mean(x)
  STD = np.std(x)
  return mean, STD

myvalues = np.random.normal(size=100,loc=100,scale=20)

# Feed the following array into your function
A = myfunc1(myvalues)
# print out the mean and standard deviation
# use a formatted print statement to print two decimal places
STd = A[1]
print(f"The standard deviation for the random array is: {STd:.2f}")
```
## ODE'S
Ordinary Differential Equations and they are equation that can be used to find a variable/function. "Ordinary" means only one variable you can find and "Differential Equation" is basically a equation with a derivative in it.  

Solving the ODE $\frac{dN}{dt} = - \frac{N}{\tau}$:
1. Separate variables
$$\frac{dN}{N} = - \frac{dt}{\tau}$$
2. Integrate
$$\int_{N_0}^N \frac{dN}{N} = - \int_0^t \frac{dt}{\tau}$$
$$ln(N/N_0) = -\frac{1}{\tau} t$$
3. Raise each side to the exponential
$$e^{ln(N/N_0)} = e^{-\frac{1}{\tau} t}$$
$$N/N_0 = e^{-\frac{t}{\tau}}$$
4. This gives the analytic solution to how the number of nuclei changes with time:
$$N(t) = N_0 e^{-\frac{t}{\tau}}$$
## Taylor Expansion
A Taylor expansion is a mathematical representation of a function by an infinite series of polynomials around a point. From this, taylor expansion can be very useful for finding very precise calculations to a function that is very complex. 

## Euler Method
The Euler method is a numerical procedure used to approximate the solution to ordinary differential equations (ODEs). Using taylor epansion from the subsection above, we were able to implament it into the original ODE.

Taylor Expansion for $N(t)$ as
$$N(t + Δt) ≈ N(t) + \frac{dN}{dt} \Delta t$$
We can then substitute $\frac{dN}{dt} = - \frac{N}{\tau}$ to get
$$N(t + Δt) ≈ N(t) - \frac{N}{\tau} \Delta t$$

# Eulor's Method
The function below will initialize the values for the number of surviving Uranium nuclei ($N_U$) changes with time.
* The Should Be Input
  * N0 = initial number of nuclei
  * tau = decay half-life of the nuclei
  * tmax = how long to calculate N and time
  * dt = the time step to use for advancing the system
* The Function Will
  * calculate nsteps (this is tmax/dt), and make sure nsteps in an integer.
  * define arrays for time *t* and the number of surviving nuclei *n_nuclei*.  These array should initially be set to zero, and they should have be *nsteps* long.
  * set the first element of *n_nuclei* to N0
* Will Return
  * *t, n_nuclei* arrays
```python
def initialize(N0,tau,tmax,dt):
  nsteps = int(tmax/dt)
  t = np.zeros(nsteps,'f')
  n_nuclei = np.zeros(nsteps,'f')
  n_nuclei[0] = N0
  return t, n_nuclei
```
Below will bw the function implamneting eulors Method to the previous function intializing the varaibles. 
*The function will include:
  * input
    * time array, *t*
    * array containing the number of surviving nuclei at each time step, *n_nuclei*
    * dt
    * tau


* the function will
  * loop over arrays and calculate:

  ```
  n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau * dt
  t[i] = t[i-1] + dt
  ```  

* return
  *  *t, n_nuclei* arrays
that is how you can apply the Euler method to approximate the decline of Uranium atoms
# Analytic Solution
# Effect of Time Step