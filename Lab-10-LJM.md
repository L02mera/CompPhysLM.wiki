# Goal

we explore stochastic particle movement in various dimensions, including one-dimensional random walks, two-dimensional random walks, and diffusion processes, focusing on understanding the behavior and dynamics of particles under random motion.

# Summary

This lab explores various aspects of random walks and Brownian motion through simulations and visualizations. It begins with rolling a fair six-sided die multiple times and observing the distribution of outcomes, demonstrating how the distribution tends towards uniformity with increasing rolls. Next, one-dimensional random walkers' behavior is investigated, showcasing their position evolution over steps and the relationship between step size and mean square distance. Two-dimensional random walks are then simulated, illustrating the erratic motion of particles in two dimensions. Finally, Brownian motion within a confined space is analyzed, with animations depicting the particle's trajectory and its historical path. Overall, the lab provides insights into the stochastic processes underlying random walks and Brownian motion, emphasizing their diffusive nature and unpredictable behavior.

# Imports

the imports necessary for this lab
```python
import numpy as np
from matplotlib import pyplot as plt\

from matplotlib.animation import FuncAnimation
from matplotlib import rc
```

# Rolling A Die

This task involves creating a function called `rolldie` that simulates rolling a fair six-sided die and returns the result. This function is then called 10, 100, and 1000 times, and histograms are created from the resulting values for each case. Finally, the histograms for the different numbers of rolls are plotted side by side in one figure to visualize the distribution of outcomes.

**QUESTION FROM LAB**
* Comment on the distribution and how it changes as the number of rolls increases.

From running the code over and over again i can see somewhat of a relation from rolling 10 dices and rolling 1,000 dices. from the 10 die roll, the output is very inconsistent compared to the 1,000 die roll which has more consistency for the output.

this is my code:
```python
def roll_die():
    return np.random.randint(1, 7)

# call your function and make your plot here

plt.figure(figsize=(18,5))
plt.subplot(1,3,1)
#Rolling 10 times
num_rolls1 = 10
roll_result1 = []
for _ in range(num_rolls1):
    roll_result1.append(roll_die())
plt.hist(roll_result1,bins=np.arange(1,8))

plt.subplot(1,3,2)
#Rolling 100 times
num_rolls2 = 100
roll_result2 = []
for _ in range(num_rolls2):
    roll_result2.append(roll_die())
plt.hist(roll_result2,bins=np.arange(1,8))


plt.subplot(1,3,3)
#Rolling 1000 times
num_rolls3 = 1000
roll_result3 = []
for _ in range(num_rolls3):
    roll_result3.append(roll_die())
plt.hist(roll_result3,bins=np.arange(1,8))

```

one example output is hown here:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/fc6ad2ab-63ce-42a3-ab77-16959dbd4e5d)

The plot consists of three histograms, each representing the outcomes of rolling a fair six-sided die 10, 100, and 1000 times. As the number of rolls increases, the distribution of outcomes tends to approximate a uniform distribution, indicating the fair nature of the die.

# Random Walkers 1D

In this part we start looking at the behavior of a one-dimensional random walker, assuming discrete steps of length 1 and equiprobable movement in either left (negative) or right (positive) directions. The direction of each step is determined by a random number drawn from a uniform distribution, with probabilities assigned accordingly. The experimental setup assumes a constant time interval between steps, enabling the step number to serve as a proxy for time.

This involves creating a function named `randomwalker` that calculates the position of a random walker over a specified number of steps. The function takes two optional arguments: `Nsteps`, representing the number of steps with a default value of 100, and `stepsize`, representing the size of each step with a default value of 1. Within the function, an array `x` of length `Nsteps` is initialized to store the walker's positions at each step, and the position of the walker is calculated at each step. Finally, the function returns the array of positions.


My code is Here:
```python
# Your randomwalker function here
def randomwalker(Nsteps=100,stepsize=1):
  '''
  This function will calculate the position of a random walker

  Arrays:
  x: Amount of steps
  pos: Postion of the walker
  '''
  x = np.zeros(Nsteps)
  for i in range(1,Nsteps):
    randnum = np.random.random()
    if randnum < 0.5:
      x[i] = x[i-1]-stepsize
    else:
      x[i] = x[i-1]+stepsize
  return x
```

## Two Random Walkers

This entails utilizing the `randomwalker` function to determine the positions of two walkers as they take 100 steps each. A plot is generated to illustrate the position of each walker against the step number, with distinct symbols used for clarity. The graph is appropriately labeled to convey the step number on the x-axis and the walker's position on the y-axis.

My Code:
```python
# your code and graph here
Subject1 = randomwalker()
Subject2 = randomwalker()

plt.plot(Subject1,'b*',label='Walker 1')
plt.plot(Subject2,'ro',label='Walker 2')
plt.xlabel('Number Of Steps')
plt.ylabel('Position')
plt.legend()
```

The plot:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/824b36e4-7d35-4704-9c0d-1e21eaa92689)


This code illustrates the positions of two random walkers as they take 100 steps each. The x-axis represents the step number, while the y-axis indicates the position of each walker. Walker 1 is represented by blue asterisks, and Walker 2 is represented by red circles. The plot visually demonstrates the random movement of the walkers over the course of 100 steps.

## The mean square distance

This part aims to plot the average of the square of the distance, $\langle x^2 \rangle$, against the step number. The calculation will be performed for a sample of 500 walkers, each taking 100 steps. Following this, a curve will be fitted to the data to represent the best-fit relation between $\langle x^2 \rangle$ and the step number.

My code:

```python
Nwalkers = 500
Nsteps = 100
# create an array xsq_sum to store 100 values of the x^2
xsq_sum = np.zeros(Nsteps)
# create a loop to call your function 500 times (or Nwalkers times)
for i in range(1,Nwalkers):
  x = randomwalker()
# after each call, square the x values that are returned and add them to xsum
  xsq_sum += x**2
# once the loop is over, divide xsum by the number of walkers to get xsq_ave
xsq_ave = xsq_sum/Nwalkers


# create a plot of xsq_ave versus the number of steps.
Stpar = np.arange(Nsteps)
plt.plot(xsq_ave,'k',label='Average Walker Path')
# fit a polynomial to your data
c = np.polyfit(Stpar,xsq_ave,1)
# plot the best-fit polynomial with the data
J = np.polyval(c,Stpar)
plt.plot(J,'y--',label='Best-Fit Line')
plt.legend()
```

This than plots:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/010d5c22-1564-40a0-8a0d-b7af82f3a425)

This shows $\langle x^2 \rangle$ against the step number, along with a best-fit line obtained by fitting a polynomial to the data. The plot visually illustrates the trend of $\langle x^2 \rangle$ with increasing step number, along with the linear approximation provided by the best-fit line.


## Relationship Step Size And Best-Fit

This task involves repeating the calculation of $\langle x^2 \rangle$ for step sizes of 2, 3, and 4. The process remains similar to the original calculation, but with the step size parameter adjusted accordingly. The resulting values of $\langle x^2 \rangle$ will provide insights into how the mean square distance changes with different step sizes.

**QUESTION FROM LAB**
1. What is the general relation between the slope and the step size?

The general solution for this scernario is basically the larger the stepsize the larger the slop of the walk

2. How does the root-mean-square distance $\sqrt{\langle x^2 \rangle}$ scale with time?

The root-mean-square distance $\sqrt{\langle x^2 \rangle}$ scales with time as a linear function.


My Code:
```python
# Your code here
plt.figure(figsize=(16,7))
Nwalkers = 500
Nsteps = 100
# create an array xsq_sum to store 100 values of the x^2
xsq_sum2 = np.zeros(Nsteps)
# create a loop to call your function 500 times (or Nwalkers times)
for i in range(1,Nwalkers):
  x2 = randomwalker(100,2)
# after each call, square the x values that are returned and add them to xsum
  xsq_sum2 += x2**2
# once the loop is over, divide xsum by the number of walkers to get xsq_ave
xsq_ave2 = xsq_sum2/Nwalkers

plt.subplot(2,3,1)
# create a plot of xsq_ave versus the number of steps.
plt.plot(xsq_ave2,'k',label='Average Walker Path With 2 Size Steps')
# fit a polynomial to your data
c2 = np.polyfit(Stpar,xsq_ave2,1)
# plot the best-fit polynomial with the data
J2 = np.polyval(c2,Stpar)
plt.plot(J2,'y--',label='Best-Fit Line')
plt.title(f'The slope is {c2[0]:.4f}')
plt.legend()




# create an array xsq_sum to store 100 values of the x^2
xsq_sum3 = np.zeros(Nsteps)
# create a loop to call your function 500 times (or Nwalkers times)
for i in range(1,Nwalkers):
  x3 = randomwalker(100,3)
# after each call, square the x values that are returned and add them to xsum
  xsq_sum3 += x3**2
# once the loop is over, divide xsum by the number of walkers to get xsq_ave
xsq_ave3 = xsq_sum3/Nwalkers

plt.subplot(2,3,2)
# create a plot of xsq_ave versus the number of steps.
plt.plot(xsq_ave3,'k',label='Average Walker Path With 3 Size Steps')
# fit a polynomial to your data
c3 = np.polyfit(Stpar,xsq_ave3,1)
# plot the best-fit polynomial with the data
J3 = np.polyval(c3,Stpar)
plt.plot(J3,'y--',label='Best-Fit Line')
plt.title(f'The slope is {c3[0]:.4f}')
plt.legend()




# create an array xsq_sum to store 100 values of the x^2
xsq_sum4 = np.zeros(Nsteps)
# create a loop to call your function 500 times (or Nwalkers times)
for i in range(1,Nwalkers):
  x4 = randomwalker(100,4)
# after each call, square the x values that are returned and add them to xsum
  xsq_sum4 += x4**2
# once the loop is over, divide xsum by the number of walkers to get xsq_ave
xsq_ave4 = xsq_sum4/Nwalkers

plt.subplot(2,3,3)
# create a plot of xsq_ave versus the number of steps.
plt.plot(xsq_ave3,'k',label='Average Walker Path With 4 Size Steps')
# fit a polynomial to your data
c3 = np.polyfit(Stpar,xsq_ave3,1)
# plot the best-fit polynomial with the data
J3 = np.polyval(c3,Stpar)
plt.plot(J3,'y--',label='Best-Fit Line')
plt.title(f'The slope is {c3[0]:.4f}')
plt.legend()





# create an array xsq_sum to store 100 values of the x^2
xsq_sum2 = np.zeros(Nsteps)
# create a loop to call your function 500 times (or Nwalkers times)
for i in range(1,Nwalkers):
  x2 = randomwalker(100,2)
# after each call, square the x values that are returned and add them to xsum
  xsq_sum2 += np.sqrt(x2**2)
# once the loop is over, divide xsum by the number of walkers to get xsq_ave
xsq_ave2 = xsq_sum2/Nwalkers

plt.subplot(2,3,4)
# create a plot of xsq_ave versus the number of steps.
plt.plot(xsq_ave2,'k',label='Average Walker Path With 2 Size Steps')
# fit a polynomial to your data
c2 = np.polyfit(Stpar,xsq_ave2,1)
# plot the best-fit polynomial with the data
J2 = np.polyval(c2,Stpar)
plt.plot(J2,'y--',label='Best-Fit Line')
plt.title(f'The slope is {c2[0]:.4f}')
plt.legend()




# create an array xsq_sum to store 100 values of the x^2
xsq_sum2 = np.zeros(Nsteps)
# create a loop to call your function 500 times (or Nwalkers times)
for i in range(1,Nwalkers):
  x2 = randomwalker(100,3)
# after each call, square the x values that are returned and add them to xsum
  xsq_sum2 += np.sqrt(x2**2)
# once the loop is over, divide xsum by the number of walkers to get xsq_ave
xsq_ave2 = xsq_sum2/Nwalkers

plt.subplot(2,3,5)
# create a plot of xsq_ave versus the number of steps.
plt.plot(xsq_ave2,'k',label='Average Walker Path With 3 Size Steps')
# fit a polynomial to your data
c2 = np.polyfit(Stpar,xsq_ave2,1)
# plot the best-fit polynomial with the data
J2 = np.polyval(c2,Stpar)
plt.plot(J2,'y--',label='Best-Fit Line')
plt.title(f'The slope is {c2[0]:.4f}')
plt.legend()





# create an array xsq_sum to store 100 values of the x^2
xsq_sum4 = np.zeros(Nsteps)
# create a loop to call your function 500 times (or Nwalkers times)
for i in range(1,Nwalkers):
  x4 = randomwalker(100,4)
# after each call, square the x values that are returned and add them to xsum
  xsq_sum4 += np.sqrt(x4**2)
# once the loop is over, divide xsum by the number of walkers to get xsq_ave
xsq_ave4 = xsq_sum4/Nwalkers

plt.subplot(2,3,6)
# create a plot of xsq_ave versus the number of steps.
plt.plot(xsq_ave4,'k',label='Average Walker Path With 4 Size Steps')
# fit a polynomial to your data
c4 = np.polyfit(Stpar,xsq_ave4,1)
# plot the best-fit polynomial with the data
J4 = np.polyval(c4,Stpar)
plt.plot(J4,'y--',label='Best-Fit Line')
plt.title(f'The slope is {c4[0]:.4f}')
plt.legend()
```

The Output Plot:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/6313faa4-67f3-45bb-8365-746846b6d780)

This plot has six subplots, each representing the average walker path with step sizes of 2, 3, and 4. For each step size, it calculates the average square distance over 100 steps for 500 walkers. Each subplot displays the average walker path along with a best-fit line to illustrate the relationship between the average square distance and the step number. The title of each subplot indicates the slope of the best-fit line, providing insight into how the root-mean-square distance scales with time for different step sizes.


# Random Walk in 2D

This involves simulating a random walk in two dimensions, where the walker makes steps of unit length in a random direction. The objective is to demonstrate that the motion is diffusive, indicating that the mean square displacement $\langle r^2 \rangle$ scales linearly with time $t$. Given that the step size is proportional to $t$, previous code can be adapted to calculate the mean square displacement and demonstrate the diffusive behavior of the random walk.

My Function:
```python
# write a function randomwalker2d here
def randomwalker2d(Nsteps=100,stepsize=1):
  x = np.zeros(Nsteps)
  y = np.zeros(Nsteps)

  for i in range(1,Nsteps):
    direction = np.random.random()*2*np.pi
    xnew = x[i-1] + stepsize*np.cos(direction)
    ynew = y[i-1] + stepsize*np.sin(direction)

    x[i] = xnew
    y[i] = ynew
  return x,y
```

My Plot Code:
```python
# create a test for your randomwalker2d function and plot the resulting (x,y) positions
num_steps = 1000
posx,posy = randomwalker2d(num_steps)

# Plot
plt.figure(figsize=(8, 6))
plt.plot(posx, posy, 'ko', linestyle='-',label='Walk')
plt.plot(0,0, 'yo', label='Starting Point')
plt.title('2D Random Walk')
plt.xlabel('X Direction')
plt.ylabel('Y Direction')
plt.legend()
plt.grid(True)
```

The Output Plot:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/117d6acc-d360-45fd-9f80-1ef942db7125)

The function `randomwalker2d` is designed to simulate a two-dimensional random walk by generating arrays to store the walker's positions in the x and y directions for a specified number of steps. Each step involves randomly selecting a direction in radians and moving in that direction with a step size of 1. The resulting positions are plotted, visually depicting the trajectory of the walker as it moves in two dimensions, with a yellow circle marking the starting point and black circles connected by lines representing the path of the walk.


# Brownian Motion

This part modifies the simulation program to simulate the motion of a particle confined to a box of length $L=10$. The particle starts at the center of the box and undergoes random collisions with gas molecules. If the particle reaches the edge of the box, the direction of its movement is randomly reassigned to prevent it from leaving the box. This adjustment ensures that the particle remains confined within the boundaries of the box during the simulation.

My function:
```python
def Brownian(Nsteps=100, stepsize=1, length = 10):
  xpos = np.zeros(Nsteps)
  ypos = np.zeros(Nsteps)

  xpos[0] = L/2
  ypos[0] = L/2

  for i in range(1, Nsteps):
    direction = np.random.random()*2*np.pi
    x_temp = xpos[i-1] + stepsize*np.cos(direction)
    y_temp = ypos[i-1] + stepsize*np.sin(direction)

    while (x_temp < 0) or (x_temp > length) or (y_temp < 0) or (y_temp > length):
      new_dir = np.random.random()*2*np.pi
      x_temp = xpos[i-1] + stepsize*np.cos(new_dir)
      y_temp = ypos[i-1] + stepsize*np.sin(new_dir)

    xpos[i] = x_temp
    ypos[i] = y_temp

  return xpos, ypos
```

Plot code:
```python
# plot the (x,y) position of the particle using 100 steps
num_steps = 100
x_positions, y_positions = Brownian(num_steps)

plt.figure(figsize=(8, 6))
plt.plot(x_positions, y_positions,'ko-',label='Particle Position')
plt.plot(x_positions[0], y_positions[0], 'yo', label='Starting Point')
plt.title('Brownian Motion: Particle Position (100 steps)')
plt.xlabel('X Direction')
plt.ylabel('Y Direction')
plt.legend()
plt.grid(True)
```

Plot:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/69b6b23f-cb75-4f04-9315-84e8cca2c04f)

Starting from the center of the box, the particle moves randomly in both the x and y directions over a series of steps. If the particle reaches the edge of the box during its motion, a new random direction is chosen to prevent it from leaving the confines of the box. The resulting (x, y) positions of the particle over 100 steps are plotted, with each point representing its location at a given step. This visualization demonstrates the erratic and confined nature of Brownian motion, showcasing the particle's random trajectory within the defined boundaries of the box.

Next Plot:
```python
# plot the (x,y) position of the particle using 1000 steps
num_steps = 1000
x_positions, y_positions = Brownian(num_steps)
# Plot the (x, y) position of the particle
plt.figure(figsize=(8, 6))
plt.plot(x_positions, y_positions,'ko-',label='Particle Movement')
plt.plot(x_positions[0], y_positions[0], 'yo', label='Starting Point')
plt.title('Brownian Motion: Particle Position (1000 Steps)')
plt.xlabel('X Direction')
plt.ylabel('Y Direction')
plt.legend()
plt.grid(True)
```

This then Plots:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/e55ef2c8-3883-417d-a21b-c610fe44f316)

The plot illustrates the Brownian motion of a particle within a square box of length $L=10$ over 1000 steps. Each point represents the (x, y) position of the particle at a given step, with black circles connected by lines indicating its trajectory. The starting point is denoted by a yellow circle. The plot visually captures the erratic and random movement of the particle, demonstrating its continuous displacement within the confines of the box due to collisions with gas molecules. The trajectory showcases the unpredictable nature of Brownian motion as the particle undergoes random movements in both the x and y directions.

# Animate The Brownian Motion

This task involves animating the motion of a particle in a gas using the provided code, which is based on previous animation examples. The code includes necessary functions and configurations to generate the animation, simulating the Brownian motion of the particle within a square box. The animation settings can be adjusted to ensure that the particle's movement is visible and follows the desired speed. Additionally, increasing the number of steps to 100 allows for a longer observation of the particle's motion over an extended period.

Animate Code:
```python
# ANIMATION CODE
# number of steps of random walker
nsteps = 100
print(f"Our animation will have {nsteps} timesteps")
L = 10 # length of the box that the particle is in

# call your random walker function to get the
# x and y positions
# pass in the length of the box L and the number of steps nsteps

x_positions, y_positions = Brownian(num_steps)


xrand, yrand = x_positions, y_positions


fig = plt.figure()
# set the range of our axes to the size of the box
ax = plt.axes(xlim=(0, L), ylim=(0,L))


# We also need to create an empty point that we'll draw into each frame
# This looks weird but it's just a regular plot...with no data in it!
point, = ax.plot([], [], 'ko', markersize=20)

# We need an initialization function that empties the point at the start
# of the animation
#
# These initialization routines are fairly common in other programs and
# routines.
#
# Note that all this is doing is emptying out the data!
def init():
    point.set_data([], [])
    return point,

# Now we need an animate function that takes in the step number
# and sets the values for the points
def animate(i):
    xpos = xrand[i]
    ypos = yrand[i]
    point.set_data(xpos, ypos)
    return point,

# Note that the number of frames is the number of steps here, though it doesn't have to be
# interval is the time in milliseconds between frames
# blit is whether or not to *only* draw the new stuff, see what happens when it's False
anim_walker = FuncAnimation(fig, animate, init_func=init,
                               frames=nsteps, interval=100, blit=True)

# We need this so it doesn't draw an extra figure
plt.close()


# Run the animation here
rc('animation', html='jshtml')
anim_walker
```

This animation showcases the Brownian motion of a particle within a square box of length $L=10$ over 100 steps. The particle's trajectory is represented by a black point moving within the box, with each frame depicting its position at a given step. The animation begins with the particle at the starting point, then proceeds to show its random movements as it collides with gas molecules within the box. The speed of the animation can be adjusted to ensure the particle's motion is visible and follows the desired pace.


# Bonus Part

To enhance the Brownian motion animation, a line representing the path traveled by the particle can be added in addition to the red point indicating its current location. This line will trace the particle's trajectory over the course of the animation, providing a visual representation of its movement within the square box. The addition of this path line enhances the visualization by depicting both the instantaneous position of the particle and its historical trajectory.

My Animation Code:
```python
# ANIMATION CODE
# number of steps of random walker
nsteps = 100
print(f"Our animation will have {nsteps} timesteps")
L = 10  # length of the box that the particle is in


# call your random walker function to get the
# x and y positions
# pass in the length of the box L and the number of steps nsteps
x_positions, y_positions = Brownian(nsteps,1,L)

xrand, yrand = x_positions, y_positions

fig = plt.figure()
# set the range of our axes to the size of the box
ax = plt.axes(xlim=(0, L), ylim=(0,L))

# We also need to create an empty point and line that we'll draw into each frame
point, = ax.plot([], [], 'ko', markersize=20)
line, = ax.plot([], [], lw=2)  # Line representing the path

# We need an initialization function that empties the point and line at the start
def init():
    point.set_data([], [])
    line.set_data([], []) # Line addition
    return point, line

# Now we need an animate function that takes in the step number
# and sets the values for the points and line
def animate(i):
    xpos = xrand[:i+1]
    ypos = yrand[:i+1]
    point.set_data(xpos[-1], ypos[-1])
    line.set_data(xpos, ypos)  # Update the line with the path up to current location
    return point, line

# Create the animation
anim = FuncAnimation(fig, animate, init_func=init, frames=nsteps, interval=100, blit=True)
plt.close()


rc('animation', html='jshtml')
anim
```

This animation demonstrates the Brownian motion of a particle confined within a square box of length $L=10$ over 100 steps. The particle's trajectory is depicted by a black point moving within the box, representing its current location at each step. Additionally, a line traces the path traveled by the particle up to its current position, providing a visual representation of its historical trajectory. The animation begins with the particle at the starting point and proceeds to show its random movements as it undergoes collisions with gas molecules within the box. The speed of the animation can be adjusted to ensure the particle's motion is visible and follows the desired pace.