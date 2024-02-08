# Goal

The goal for this lab was to learn about Eulor's Method and create the method through colab to understand how to code a series and plot plots with the outputs

# Summary

In the beginning of the lab we first had a little lecture/refresh on taylor series and series in general, but then we got into Eulor's Method and it basically gave us the basis for what we need to do for the lab itself. When we started the lab we first had a small function problem to do for a little refresher on function which is shown. During the prelecture in the beginning of class we also had a brief explanation of Ordinary Differential Equation and we solved the equation  $\frac{dN}{dt} = - \frac{N}{\tau}$  from using separable Differential Equation. We then got into Eulor's Method which is $N(t + Δt) ≈ N(t) + \frac{dN}{dt} \Delta t$ and implementing the taylor expansions derived from the first ODE which is all shown in the Eulor's Method section. We then used these answers to put in colab code and have it working as if its a Eulor's Method calculator. Once we had these functions working with correct values, we got into visualizing the data with configure the $dt$ variable and plotting each one of the $dt$ trials in one plot.  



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

For example:

Solving this ODE $\frac{dN}{dt} = - \frac{N}{\tau}$ to get $N(t)$:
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
This function will be very important for testing whether or not the Eulor's method would work to get the same values
## Taylor Expansion
A Taylor expansion is a mathematical representation of a function by an infinite series of polynomials around a point. From this, taylor expansion can be very useful for finding very precise calculations to a function that is very complex. 

## Euler Method
The Euler method is a numerical procedure used to approximate the solution to ordinary differential equations (ODEs). Using taylor epansion from the subsection above, we were able to implement it into the original ODE.

Taylor Expansion for $N(t)$ as
$$N(t + Δt) ≈ N(t) + \frac{dN}{dt} \Delta t$$
We can then substitute $\frac{dN}{dt} = - \frac{N}{\tau}$ to get
$$N(t + Δt) ≈ N(t) - \frac{N}{\tau} \Delta t$$

# Eulor's Method
The function will initialize the values for the number of surviving Uranium nuclei ($N_U$) changes with time.
* The Input Should Be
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
The function implementing Eulor's Method to the previous function initializing the variables. 
* The function will include:
  * input
    * time array, *t*
    * array containing the number of surviving nuclei at each time step, *n_nuclei*
    * dt
    * tau


* the function will
  * loop over arrays and calculate:

  ```python
  n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau * dt
  t[i] = t[i-1] + dt
  ```  

* return
  *  *t, n_nuclei* arrays
```python
# write your calculate function here
def calculate(t,n_nuclei,dt,tau):
  i = 1
  while i < len(t):
    n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau * dt
    t[i] = t[i-1] + dt
    i = i+1
  return t,n_nuclei
```
That is how you can apply the Euler method to approximate the decline of Uranium atoms

This code is to test the initialize and calculation function
```python
############################################################
# This is your main program that will call the functions.
############################################################



# define initial values
N0 = 100
tau = 1
tmax = 5
dt = 0.05

# call initialize function
initialize(N0,tau,tmax,dt)

# call your calculate function
calculate(initialize(N0,tau,tmax,dt)[0],initialize(N0,tau,tmax,dt)[1],dt,tau)
```
Visualizing the data and putting into a plot was the next step for this lab:
```python
time = calculate(initialize(N0,tau,tmax,dt)[0], initialize(N0,tau,tmax,dt)[1], dt, tau)[0]
num_nuc = calculate(initialize(N0,tau,tmax,dt)[0], initialize(N0,tau,tmax,dt)[1], dt, tau)[1]
plt.plot(time,num_nuc,'ks')
```
This code then produced this plot:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/76d54d08-81b2-40d5-afc4-8d6119ec0581)

# Analytic Solution

From the Original ODE example we used for Radioactive decay we were able to get the $N(t)$ function which was $N(t) = N_0 e^{-\frac{t}{\tau}}$ and we compared the Analytic Solution with the Eulor's Method function code. 

```python
# plot the number of nuclei versus time using black squares
time = calculate(initialize(N0,tau,tmax,dt)[0], initialize(N0,tau,tmax,dt)[1], dt, tau)[0]
num_nuc = calculate(initialize(N0,tau,tmax,dt)[0], initialize(N0,tau,tmax,dt)[1], dt, tau)[1]
plt.plot(time,num_nuc,'ks')

# plot the analytic solution using a solid black line
y1 = N0*np.exp(-time/tau)
plt.plot(time,y1,'r')
```
This code then produce this plot:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/4f6c5e2d-cc1e-41a4-9863-c7c0047cb450)

As you can see the Eulor's Method functions made from colab that is shown in the black sqaures were very close to the Analytic Solution that is shown as a red line. 

# Effect of Time Step
The code showcases what happens to the results when configure the timesteps and you can see that the bigger the time steps the less accurate the results are to the Analytic Solution:

```python
# code to get number of nuclei and time for dt = 0.05 s
dt2 = 0.05
Z = calculate(initialize(N0,tau,tmax,dt2)[0],initialize(N0,tau,tmax,dt2)[1], dt2, tau)
print(f"1. For dt = 0.05: time={Z[0]}, Nuclei={Z[1]}")
# code to get number of nuclei and time for dt = 0.2 s
dt3 = 0.2
Z1 = calculate(initialize(N0,tau,tmax,dt3)[0],initialize(N0,tau,tmax,dt3)[1], dt3, tau)
print(f"2. For dt = 0.2: time={Z1[0]}, Nuclei={Z1[1]}")
# code to get number of nuclei and time for dt = 0.5 s
dt4 = 0.5
Z2 = calculate(initialize(N0,tau,tmax,dt4)[0],initialize(N0,tau,tmax,dt4)[1], dt4, tau)
print(f"3. For dt = 0.2: time={Z2[0]}, Nuclei={Z2[1]}")
```

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/5adba099-81cb-466b-b4d6-32877767f7da)

You can see that the table gets smaller and smaller when the time steps gets bigger and bigger.



The code and plot of the configure time steps which are all labeled differently in the plot legend:

```python
# code to plot the 3 different results
p1t = calculate(initialize(N0,tau,tmax,dt2)[0], initialize(N0,tau,tmax,dt2)[1], dt2, tau)[0]
p1nuc = calculate(initialize(N0,tau,tmax,dt2)[0], initialize(N0,tau,tmax,dt2)[1], dt2, tau)[1]
plt.plot(p1t,p1nuc,'ks',label='dt = 0.05')


p2t = calculate(initialize(N0,tau,tmax,dt3)[0], initialize(N0,tau,tmax,dt3)[1], dt3, tau)[0]
p2nuc = calculate(initialize(N0,tau,tmax,dt3)[0], initialize(N0,tau,tmax,dt3)[1], dt3, tau)[1]
plt.plot(p2t,p2nuc,'yo',label='dt = 0.2')


p3t = calculate(initialize(N0,tau,tmax,dt4)[0], initialize(N0,tau,tmax,dt4)[1], dt4, tau)[0]
p3nuc = calculate(initialize(N0,tau,tmax,dt4)[0], initialize(N0,tau,tmax,dt4)[1], dt4, tau)[1]
plt.plot(p3t,p3nuc,'c*',label='dt = 0.5')

# code to plot the analytic solution
y1 = N0*np.exp(-time/tau)
plt.plot(time,y1,'r',label='Analytic Solution')
plt.xlabel('Time')
plt.ylabel('Number of Nuclei's')
plt.legend()
```

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/7e1a8c9b-8f08-4f39-9b82-a1b838f59223)

## Air Resistance 
(2/7) wednesday class went over a 2d motion physics problem of a object moving to the right without air resistance and with air resistance. We went over how air resistance was done mathematically first on paper and then we would apply it to the Eulor's Method code and plotted to visualize the data. First when starting the coding assignment we went over a quick little problem for another refresher. This is why Eulor's Method is useful for solving differential equations when analytical solutions are impractical. In more difficult scenarios with varying forces, the method can still be applied by incorporating these forces into the iterative process. The accuracy of the results depends on the size of the timestep, with smaller timesteps generally yielding more accurate solutions at the expense of increased computational cost. Choosing an appropriate timestep involves balancing accuracy and computational efficiency, often through experimentation or employing adaptive timestep control techniques.

```python
def req_parallel(rlist):
  Req = 0
  for i in range(len(rlist)):
    Req = Req + ((1)/rlist[i] )
  return 1/Req

Res1 = [10,10,10]

assert req_parallel(Res1) == 3.333333333333333

print(f"3 resistors with 10 ohms in it {Res1} gives me a resistor equivalent of {req_parallel(Res1):.2f}")



* define your variables:
  * the values of $R_1, R_2, R_3$ based on the values in the picture
  * the battery voltage $V_{batt}$
* create an array with the values of the resistors.
* use your function to calculate the equivalent resistance, and save the output of your function as $Req$.
* Use Ohm's law to determine the current being drawn from the battery.
* Print out the current using a descriptive print statement.  Only print out 3 significant figures.


R1 = 10000
R2 = 2000
R3 = 1000
V_batt = 9

RESARRAY = [R1,R2,R3]

REQ = req_parallel(RESARRAY)

I = V_batt / REQ
print(f"The current is: {I}")
```
## Modeling Motion

To start off simply, let's model the motion of a bicyclist without air resistance.

We can increment velocity at each time step if we know the acceleration:

$$v_{i+1} = v_i + a \Delta t$$


In class we showed that we can determine the velocity of a bicyclist based on their power output $P$ and mass $m$ by combining the relations $a = \frac{F}{m}$ and $P = F v$:

$$ v_{i+1} = v_i + a \Delta t $$

$$ v_{i+1} = v_i + \frac{F}{m} \Delta t $$

$$ v_{i+1} = v_i + \frac{P}{m v_i} \Delta t $$

## Acceleration function

Writing a function called **acceleration** that will do the following.

* input
  * $P$ - power output of cyclist
  * $m$ - mass of the cyclist and bicycle
  * $v$ - velocity

* function will calculate acceleration as
$$ a = \frac{P}{mv} $$

* return
  * $a$ - acceleration

```python
def acceleration(P,m,v):
  a = P / (m * v)
  return a
```
## Initialize Function

* input
  * v0 - initial velocity
  * tmax - total time to run simulation
  * dt - time step
* function should
  * calculate the number of steps nsteps as tmax/dt
  * make sure nsteps is an integer
  * set up arrays for velocity (v) and time (t) using `v=np.zeros(nsteps)`
  * set the first element of the velocity array to v0
* return
  * time and velocity arrays

```python
def initialize(v0,tmax,dt):
  nsteps = int(tmax/dt)
  v=np.zeros(nsteps)
  t=np.zeros(nsteps)
  v[0]=v0
  return t,v
```

## Calculate Function

Write a function called **calculate** that will do the following.

* input
  * t - time array
  * v - velocity array
  * dt - time step
  * P - power output of cyclist
  * m - mass of cyclist
* function should
  * calculate velocity and time arrays using Euler method
  ```python
  v[i] = v[i-1] + acceleration(P,m,v[i-1]) * dt
  t[i] = t[i-1] + dt
  ```
* return
  * time and velocity arrays

```python

def calculate(t,v,dt,P,m):
  for i in range(1,len(t)):
    v[i] = v[i-1] + acceleration(P,m,v[i-1]) * dt
    t[i] = t[i-1] + dt
  return t,v
```

**Running your code**

Set the power output of the rider to 400 Watts.  Set the mass to 70 kg, and the initial velocity to 4 m/s.  Set the time step to 0.1 seconds, and run the calculation out to 200 seconds.

```python
############################################################
# This is your main program that will call the functions.
############################################################


# define variables and initial conditions

P = 400
m = 70
v0 = 4
dt = 0.1
tmax = 200

# call initialize and save output as t,v

t , v = initialize(v0,tmax,dt)
# call calculate, and save output as tnoair,vnoair
tnoair,vnoair = calculate(t,v,dt,P,m)

# plot velocity vs time with a line
plt.plot(tnoair,vnoair,'k-',label='Acceleration')
# be sure to label the x and y axes
plt.xlabel('Time no air')
plt.ylabel('V no air')
# include a legend and figure title
plt.legend()
plt.title('Acceleration plot')
```
This code then plots this:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/b493a104-22bd-47d5-a916-603bf8401ecc)

## Adding Air Resistance

We will make our model for the cyclist more realistic by adding the effects of air resistance.  We model the air resistance as having a quadratic dependence on velocity:
$$ F_{drag} = -B_2 v^2$$
where $B_2 = \frac{1}{2} C \rho A$.
* C = constant.  Set this equal to 0.5
* rho is the density of air.  Set this to 1.225 kg/m$^3$ for the density of air at sea level.
* A is the cross-sectional area of the cyclist, and we will use 0.33 m$^2$

Writing a function called **accel_resist**

* input
  * $P$ - power output of cyclist
  * $m$ - mass
  * $v$ - velocity
  * B2 - coefficient of air resistance

* function will calculate acceleration as
$$ a = \frac{P}{mv} - \frac{B_2}{m} v^2 $$

* return
  * $a$ - acceleration

```python
# your accel_resist function here
def accel_resist(P,m,v,B2):
  a = (P/(m*v))-((B2/m)*v**2)
  return a
```
**New Calculate Function**

The function is called **calculate_resist** that will do the following.

* input
  * t - time array
  * v - velocity array
  * dt - time step
  * P - power output of cyclist
  * m - mass of cyclist
  * B2 - coefficient of air resistance
* function should
  * calculate velocity and time arrays using Euler method
  ```python
  v[i] = v[i-1] + accel_resist(P,m,v[i-1],B2) * dt
  t[i] = t[i-1] + dt
  ```
* return
  * time and velocity arrays

```python
def calculate_resist(t,v,dt,P,m,B2):
  for i in range(1,len(t)):
    v[i] = v[i-1] + accel_resist(P,m,v[i-1],B2) * dt
    t[i] = t[i-1] + dt
  return t,v
```

**Running the code with an example**

```python
############################################################
# This is your main program that will call the functions.
############################################################

# set up variables

P = 400
m = 70
v0 = 4
dt = 0.1
tmax = 200
rho = 0.5
C = 1.225
A = 0.33

# calculate B2
B2 = (1/2)*C*rho*A

# call intialize, save output as t,v
t,v = initialize(v0,tmax,dt)
# calculate the Euler method with no air resistance
# save output as tnoair, vnoair
tnoair,vnoair = calculate(t,v,dt,P,m)

# call intialize, save output as t,v
t,v = initialize(v0,tmax,dt)
# calculate the Euler method WITH air resistance
# save output as tair, vair
tair, vair= calculate_resist(t,v,dt,P,m,B2)

###############################################################
# PLOT YOUR RESULTS
###############################################################

# open a figure, and make your figure size (6,6)
plt.figure(figsize=(6,6))
# plot velocity with no air resistance vs time with a solid line
plt.plot(tnoair,vnoair,'k-',label='No air resistance')
# plot velocity with air resistance vs time with a dashed line
plt.plot(tair,vair,'k--',label='with air resistance')
# be sure to label the x and y axes
plt.xlabel('Time(sec)')
plt.ylabel('Velocity(m/s)')
# include a legend and figure title
plt.title('Velocity air and no air resistance plot')
plt.legend()
```

This would then produce this plot:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/f97d6343-24e6-459b-96f5-59e99f61c55c)

The plots shows the big change when air resistance is involved
