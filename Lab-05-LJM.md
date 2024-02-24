# Goal

The goal for this lab was to get a understanding of simple harmonic oscillators (SHO) and how it can be visualized in a plot/graph. Also learn the math behind the SHO to create the graphs from raw data using a spring that was hanging from a stand. 

# Summary

In the beginning of the lab we first had to figure out how SHO worked and get a refresher of the equations needed to visualize the raw data. To even get the raw data we need to set up a experiment that can be represented as SHO like a spring hanging on a stand with a weight on the other end so that the spring can be oscillating back and forth. We then used a laser to know the weights exact location every millisecond and collected that data from a program called "graph analysis". we then took this raw data dn implemented it into colab to then use it for future plots/graphs to visualize the raw data. Once plotting the data to visualize what's going on we then implement Eulor's Method and see what that brings us compare from the collected data from the beginning. 

# Part 1

## Importing necessities 
'''python
import numpy as np
from matplotlib import pyplot as plt
'''

## Uploading Data
```python
from google.colab import files

uploaded = files.upload()

for fn in uploaded.keys():
  print('User uploaded file "{name}" with length {length} bytes'.format(
      name=fn, length=len(uploaded[fn])))
```
## Reading Data

```python
# use astropy to read in your data file
from astropy.table import Table
data = Table.read("Spring-data.csv")

# save the time and position data
time = data['Data Set 1:Time(s)']
position = data['Data Set 1:Position(m)']

# subtract the mean of the position from the position
X = position - np.mean(position)
```

# Raw Data Plots

For the first plot we will plot the position vs time

```python
# code to plot your position vs time data here
plt.plot(time, position)
plt.xlabel('Time')
plt.ylabel('Position')
plt.title('Position vs Time')
```

This Code then produces this plot:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/5b0a1525-7466-4eb6-adec-8445b4f5b31c)


From the plot of position vs time, I estimated the amplitude  A  and the period  T  of the motion.

```python
import math
# values of period and amplitude from the graph
A = np.max(X) # amplitude in m
T =  1.25 # period in sec
```

Once i got those 2 values i then proceed to calculate Omega ($w$)

```python
# calculate omega
omega = ((2*math.pi)/T)
```
## Comparing Plots
Using the values calculated and estimated we can now use that to compare what the analytical solution plot looks like compared to our raw data plot. First we need to make a function to know the position of the SHO and define Phi for the phase constant. 

```python
# write a function to calculate the position of the SHO
# input = A, omega, phi, t
# return = position
phi = math.pi / 4

def calculate(A,omega,phi,t):
  SH0 = A * np.cos(omega* t - phi)
  return SH0
```

using this function we can now plot both of the plots in one figure to compare

```python
# enter your code to plot your data and analytic solution
# be sure to use your function

plt.plot(time, X, 'y',label='Data Plot')
plt.xlabel('Time')
plt.ylabel('Position')
plt.title('Position vs Time')



plt.plot(time, calculate(A,omega,phi,time), 'ok',label='Analytic Solution')
plt.xlabel('Time')
plt.ylabel('Position')
plt.title('Position vs Time')
plt.legend(bbox_to_anchor=(1.05, 1), loc='upper left')
```

This code then shows this plot:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/bba22f52-47de-4a05-af2b-259582a327d0)

Calculating the last couple of variable for part 2

```python
# calculate spring constant
m = .1
k = omega**2 * m

# calculate initial position here
x_0 = X[0]

# calculate the initial velocity here
Velocity = data['Data Set 1:Velocity(m/s)']
```

# Part 2

## Function to calculate acceleration

The function **acceleration** will do the following:

* Input
  * spring constant, $k$
  * mass, $m$
  * displacement from equilibrium, $dx$

* The functions purpose is to calculate the acceleration using Hooke's law.

* The function will return acceleration

```python
def accelerationHL(k, m, dx):
    """
    Description: Calculate acceleration using Hooke's law.

    Parameters:
    k : Spring constant (N/m).
    m : Mass (kg).
    dx : Displacement from equilibrium (m).

    Return:
    Acceleration calculated using Hooke's law.
    """
    # Hooke's law: F = -k * x
    # Acceleration: a = F / m
    # As force is proportional to displacement, and in the opposite direction (-k * dx)
    a = -((k * dx) / m)
    return a
```

## Initialize Function

* Input
  * initial position, $x_0$
  * initial velocity, $v_0$
  * total time, $tmax$
  * time step, $dt$

* The functions purpose is to:
  *  calculate the number of time steps
  ```
  nsteps = int(tmax/dt)
  ```
  * create the time, position and velocity arrays using `np.zeros`
  * set the first value of the position array to $x_0$
  * set the first value of the velocity array to $v_0$

* The function would return
  * time array
  * position array
  * velocity array

```python
# write your initialize function
# be sure to include your multi-line comment string
def initialize(x0, v0, tmax, dt):
    """
    Description: Initialize arrays for time, position, and velocity.

    Parameters:
    x0 : Initial position.
    v0 : Initial velocity.
    tmax : Total time.
    dt : Time step.

    Return:
    Time array.
    Position array.
    Velocity array.
    """
    # Calculate the number of time steps
    nsteps = int(tmax / dt)

    # Create arrays
    time = np.zeros(nsteps)
    position = np.zeros(nsteps)
    velocity = np.zeros(nsteps)

    # Set initial values
    position[0] = x0
    velocity[0] = v0

    return time, position, velocity
```

## Function To Calculate Euler

* Input
  * time array
  * position array
  * velocity array
  * spring constant, $k$
  * mass, $m$
  * time step, dt

* The function is going calculate the position and velocity as a function of time using the Euler method.

* Return
  * time array
  * position array
  * velocity array

```python
# write your calculate function here
def calculate(time, position, velocity, k, m, dt):
    """
    Description: Calculate position and velocity as a function of time using the Euler method.

    Parameters:
    time : Time array.
    position : Position array.
    velocity : Velocity array.
    k : Spring constant.
    m : Mass.
    dt : Time step.
    xeq : Equilibrium position. Default is 0.

    Return:
    Updated time array.
    Updated position array.
    Updated velocity array.
    """
    # Update position and velocity using Euler's method
    for i in range(1, len(time)):
        velocity[i] = velocity[i - 1] + accelerationHL(k,m,position[i-1]) * dt
        position[i] = position[i - 1] + velocity[i - 1] * dt
        time[i] = time[i-1] + dt

    return time, position, velocity
```

## Writing The Main Program

```python
# define the values for the initial position and velocity
# use the values you determined from Part 1
import math
x0 = 0.06458216551506868
vx0 = 0.2074448267618815

# Enter the period you determined from Part 1
T = 1.25

# set the amplitude, mass and spring constant to the values from Part 1
A = 0.08488219622338167
m = .1
omega = ((2*math.pi)/T)
k = omega**2 * m

# set the time step to a small fraction of the period
dt = T / 100

# set tmax to 5x the period
tmax = 5 * T

# call initialize
time_array1, position_array1, velocity_array1 = initialize(x0, vx0, tmax, dt)

# call calculate
time_array2, position_array2, velocity_array2 = calculate(time_array1, position_array1, velocity_array1, k, m, dt)
# plot position versus time
# set the figure size to (8,6)
plt.figure(figsize=(8, 6))
plt.plot(time_array2, position_array2, label='Lab Solution')

# overplot your analytic solution from Part 1
t_analytic = np.linspace(0, tmax, 1000)
x_analytic = A * np.cos(2 * np.pi / T * t_analytic)
plt.plot(t_analytic, x_analytic, linestyle='--', color='red', label='Analytic Solution')

plt.title('Position vs Time')
plt.xlabel('Time')
plt.ylabel('Position')
plt.legend()
```

This Code Then Plots this:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/f1ba3b95-6af1-4d67-a242-99aab7b3b72e)


# Conservation of Energy

The total mechanical energy of a mass oscillating on a spring is:

$$ E = KE + PE  $$

For a one-dimensional oscillator that is moving only in the x direction, the total energy is:

$$ E = \frac{1}{2}m v_x^2 + \frac{1}{2} k x^2 $$


**Questions From Lab**

Briefly answer the following questions in your wiki summary.
1. Does your Euler solution conserve energy?  

The Euler solution may exhibit energy drift due to numerical errors, leading to less-than-perfect conservation of energy over time.

2. Is the Euler method a good approach for modeling oscillatory motion?

The Euler method, while straightforward, may not accurately capture the dynamics of oscillatory motion due to its first-order accuracy and potential for energy drift.

```python
# Your plot of energy vs time here

# Initial conditions
E_values = 0.5 * m * velocity_array2 ** 2 + 0.5 * k * position_array2 ** 2  # Initial total energy

# Plot total energy versus time
plt.figure(figsize=(10, 6))
plt.plot(time_array2, E_values,'k', label="Total Energy")
plt.xlabel("Time (s)")
plt.ylabel("Total Energy (J)")
plt.title("Total Energy vs. Time")
plt.legend()
```
This code Plots:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/4259dbc7-19f7-4365-8aa1-26c01a76a6af)


# Euler-Cromer Solution

* This Section Adjust the code so that the $\omega_{i+1}$ is used to calculate $\theta_{i+1}$.
* Replot the position vs time.
* Replot total energy vs time.


**Questions From Lab**

Briefly answer the following questions in your wiki summary.
1. What is different about the Euler vs Euler-Cromer method?

The Euler method updates the position and velocity of a system sequentially, while the Euler-Cromer method updates the velocity first, then the position.

2. Does the Euler-Cromer solution conserve energy?

Yes, the Euler-Cromer solution typically conserves energy better than the regular Euler method due to its implicit nature.

```python
# your euler_cromer_calculate
def euler_cromer_calculate(time, position, velocity, k, m, dt):
    """
    Description: Calculate position and velocity as a function of time using the Euler method.

    Parameters:
    time : Time array.
    position : Position array.
    velocity : Velocity array.
    k : Spring constant.
    m : Mass.
    dt : Time step.
    xeq : Equilibrium position. Default is 0.

    Return:
    Updated time array.
    Updated position array.
    Updated velocity array.
    """
    # Update position and velocity using Euler's method
    for i in range(1, len(time)):
        velocity[i] = velocity[i - 1] + accelerationHL(k,m,position[i-1]) * dt
        position[i] = position[i - 1] + velocity[i] * dt
        time[i] = time[i-1] + dt

    return time, position, velocity
```

We then use this function to compare plots again

```python
# copy your main function cell from above
# call euler_cromer_calculate instead of calculate
L = 1.0
g = 9.81
theta0 = np.pi / 6
omega0 = 0.0
dt = 0.01
tmax = 10.0


time_array3, position_array3, velocity_array3 = initialize(x0, vx0, tmax, dt)
# Calculate using Euler-Cromer method
time_array3, position_array3, velocity_array3 = euler_cromer_calculate(time_array3, position_array3, velocity_array3, k, m, dt)

# Plot position vs time 

t_analytic2 = np.linspace(0, tmax, 1000)
plt.figure(figsize=(10, 6))
plt.plot(time_array3, position_array3, label='Position (theta)')
plt.plot(t_analytic2, x_analytic, linestyle='--', color='red', label='Analytic Solution')
plt.xlabel('Time (s)')
plt.ylabel('Position (radians)')
plt.title('Position vs. Time (Euler-Cromer Method)')
plt.legend()
```

This code then plotted this:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/d06add81-f7b4-4ea0-90fe-40b99f7a2521)

Using the Same function 


we then can plot total energy vs time but the output from the Euler-Cromer solution.

```python
# copy your total energy vs time plot from above
# but plot the output from the Euler-Cromer solution here

E_values = 0.5 * m * velocity_array3 ** 2 + 0.5 * k * position_array3 ** 2  # Initial total energy
plt.figure(figsize=(10, 6))
plt.plot(time_array3, E_values,'k', label="Total Energy")
plt.xlabel('Time (s)')
plt.ylabel('Total Energy (J)')
plt.title('Total Energy vs. Time (Euler-Cromer Method)')
plt.legend()
plt.ylim(-0.1,0.1)
```

This then plotted:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/7c13e8f4-3669-42c9-a8c4-f58bd7b510ea)


