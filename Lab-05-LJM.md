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

The acceleration function computes the acceleration of a mass attached to a spring based on Hooke's law. It takes three inputs: the spring constant (k), the mass (m), and the displacement from the equilibrium position \( dx \). Hooke's law states that the force exerted by a spring is directly proportional to its displacement from equilibrium. Therefore, the acceleration can be determined by dividing the force exerted by the mass by its mass. The function computes this acceleration and returns it as the output.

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

The function initializes arrays for time, position, and velocity based on provided initial conditions and parameters. Firstly, it calculates the number of time steps, $n_{\text{steps}}$, by dividing the total time, $t_{\text{max}}$, by the time step, \( dt \). It then creates arrays for time, position, and velocity using NumPy's `np.zeros` function, with sizes determined by $n_{\text{steps}}$. The initial position, $x_0$, and initial velocity, \( v_0 \), are assigned to the first elements of their respective arrays. Finally, it returns the time array, position array, and velocity array as the output of the function. This structured approach facilitates the simulation of dynamic systems over specified time intervals, allowing for detailed analysis and modeling of physical phenomena.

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

The function takes arrays representing time, position, and velocity as input, denoted as \( \text{time\_array} \), \( \text{position\_array} \), and \( \text{velocity\_array} \) respectively, along with parameters such as the spring constant \( k \), mass \( m \), and time step \( dt \). Within the function, it iterates through each time step, updating the position and velocity using the Euler method. This involves computing the new position \( x_i \) and velocity $v_i$ based on the previous values $x_{i-1}$ and $v_{i-1}$, as well as the acceleration, which is determined by the spring constant \( k \), the current position $x_{i-1}$, and the mass \( m \). These updated position and velocity values are then stored in their respective arrays. After iterating through all time steps, the function returns the updated time array, position array, and velocity array as the output. This enables the simulation of the mass-spring system's behavior over a specified time interval using numerical methods.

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

The code initializes variables for the initial position and velocity, as well as parameters like period, amplitude, mass, spring constant, time step, and maximum time. It then calls two functions: `initialize` to set up arrays for time, position, and velocity, and `calculate` to compute the position and velocity arrays using numerical methods. Subsequently, it plots the position versus time, comparing the numerical solution with an analytic solution. The plot is customized with appropriate labels and legends. Overall, the code serves to simulate and visualize the behavior of a dynamic system described by the provided parameters and initial conditions.

This Code Then Plots this:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/f1ba3b95-6af1-4d67-a242-99aab7b3b72e)


# Conservation of Energy

The total mechanical energy of a mass oscillating on a spring is:

The equation represents the total energy E of a one-dimensional oscillator moving solely along the x-direction. It is the sum of the kinetic energy KE and the potential energy PE of the system. The kinetic energy KE is calculated as half the mass m times the velocity $v_x$ squared, while the potential energy PE is half the spring constant k times the displacement x squared. This expression quantifies the total energy of the oscillator, capturing both its kinetic and potential components.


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


In this section, the code is modified to implement the Euler-Cromer method for numerical integration. Specifically, the angular velocity $omega_{i+1}$ is utilized to calculate the angle $theta_{i+1}$ in the updated solution. After adjusting the code accordingly, the position versus time plot is re-rendered to reflect these changes. Additionally, a plot depicting the total energy versus time is generated to provide insights into the system's energy conservation over the simulated time interval. This adjustment enhances the accuracy of the numerical solution and ensures consistency with the dynamics of the oscillator, as well as facilitates the analysis of energy conservation throughout the simulation.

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


