# Goal

The goal for this lab was to learn how air resistance would be like during a projectile instead of a object just dropping from some height and visualizing buy plots in python. 

# Summary 

For this lab we implemented the Euler method to model systems that are changing with time. The whole idea was: If we can describe how the system changes with time, then we can determine how the system changes by stepping it forward in time using tiny intervals of time. This is the basic idea behind the Euler method. We then used this for a projectile with air resistance on an object with initial velocity going at angle for its x component and y components. After this we then got to exploring a little bit of the arrange function built into numpy to basically have a range of numbers to start from any point within the limit and make the next steps be any size you need. We explored a bit of it with infusing the arrange function into the euler's method code to visualize what the position would look like from different angles.  

# Practice

Before starting the lab, we had to do one problem to keep building our function-writing skills.

**The problem**: Write a function that calculates your course grade according to the following weights:

| Category | Weight |
|-----| -----|
|Homework, Activities, and Labs |35%|
| Quizzes |15%|
|Midterm Project and Exam | 20%|
|Final Project | 10%|
|Final Exam |20%|

Function requirements:
* input
  * list/array of grades
  * weights for each category
* return
  * course grade

```python
# import numpy and pyplot here
import numpy as np
from matplotlib import pyplot as plt

# your function here
def Grading(G,W):
  Course_Grade = 0
  for i in range(len(G)):
    Course_Grade += (W[i]/100) * G[i]
  return Course_Grade


# create a list of grades
Grades = [0,100,100,100,0]
# create the list of weights
Weight = [35,15,20,10,20]
# Feed the following array into your function
a = Grading(Grades,Weight)
# print out your course grade
# use a formatted print statement to print two decimal places
print(f"The course grade is: {a:.2f}")


###OUTPUT###

The course grade is: 45.00
```

# Projectile Motion

this is when we try to apply the Euler to 2D projectile motion with air resistance. The Euler method will help us keep track of both the position and velocity versus time in both the x and y direction.

```python
x[i] = x[i-1] + vx[i-1]*dt
vx[i] = vx[i-1] + ax(input_parameters)*dt

y[i] = y[i-1] + vy[i-1]*dt
vy[i] = vy[i-1] + ay(input_parameters)*dt
```

We first have to set the initial values

```python
# enter the mass, radius of cannon ball
m = 15 # what is a good value for the mass of a cannon ball
r = 0.15 #radius of cannon ball

# enter acceleration
g = 9.81

# enter initial conditions
theta0_deg = 30 # degrees
theta0 = np.radians(theta0_deg)
y0 = 100
x0 = 0

# determine the initial x and y velocities
v0x = 30
v0y = 30

# enter time step dt
dt = .1



# calculate B2 here and save it as myB2
C = .5
rho = 1.225
A = np.pi * (r) ** 2
myB2 = C * rho * A
```
## Y Acceleration 

The function will contain
* input
  * v = velocity of object
  * m = mass of object
  * B2 = coefficient of quadratic drag term.  This should be an optional argument that has a default value of zero.
* calculate the air resistance
  * you need to keep track of the direction of velocity and make sure the drag force is always opposite of velocity.  For example, the following can be used to keep track of the direction of velocity:
  ```
  direction_v = v/np.abs(v)
  ```
  * depending on how you satisfy the above case, you may need to include a special case for when the velocity is equal to zero, which would make the ```direction_v``` equal to a nan.
* return
  * a = acceleration

My function is here:
```python
# write your function to calculate the vertical acceleration
def accel_y(Vy,B2,m):
  g = 9.8
  if Vy < 0:
    ay = -g + ((B2 *(Vy**2))/(m))
  else:
    ay = -g - ((B2 *(Vy**2))/(m))
  return ay
```

## X Acceleration

This function is similar to the Y acceleration, except there is no gravity act

```python 
# write your function to calculate the horizontal acceleration
def accel_x(Vx,B2,m):
  if Vx < 0:
    ax = (B2/m) * Vx**2
  else:
    ax = (-B2/m) * Vx**2
  return ax
```

# Calculation

When would we stop the calculation?

* Our estimate of tmax is not going to work well here because of the influence of air resistance.
* Therefore, we need another way to figure out when to stop the calculation.
* Any ideas?  Write your thoughts here.

####My Answer###
when y = 0 or while y>0

## Calculate Function

```python
# write your calculate function to compute the Euler solution for position and velocity
# NOTE: this function will initialize the x/y position and velocities as empty lists
def calculate(x0,y0,v0x,v0y,dt,B2,m):
  vx = [v0x] #Initial Value
  vy = [v0y] #Initial Value
  x = [x0] #Initial Value
  y = [y0] #Initial Value
  t = [0] #Initial Value
  i = 1
  while y[i-1] >= 0: #this loop is for every dt or timeskip
    t.append(t[i-1] + dt) 
    y.append(y[i-1]+vy[i-1]*dt)
    x.append(x[i-1]+vx[i-1]*dt)
    vx.append(vx[i-1]+accel_x(vx[i-1],B2,m)*dt)
    vy.append(vy[i-1]+accel_y(vy[i-1],B2,m)*dt)
    i=i+1
  return t, x, y, vx, vy

###CALLING THE FUNCTION###

# Call your function to run the calculation
t, x, y, vx, vy = calculate(x0,y0,v0x,v0y,dt,myB2,m)

Everything worked 
```

## Plotting
Below will be the plotting code and the plot figure to showcase the projectile in different plots

```python
# plot your results
plt.figure(figsize=(10,10))
# time vs. x
plt.subplot(2,2,1)
plt.plot(t,x,'bo', label='Position (X)')
plt.title('Time vs X')
plt.xlabel('Time')
plt.ylabel('X')
plt.legend()
# time vs. y
plt.subplot(2,2,2)
plt.plot(t,y,'ro',label='Position (Y)')
plt.title('Time vs Y')
plt.xlabel('Time')
plt.ylabel('Y')
plt.legend()
# time vs. vx
plt.subplot(2,2,3)
plt.plot(t,vx,'co',label='Velocity (X)')
plt.title('Time vs VX')
plt.xlabel('Time')
plt.ylabel('VX')
plt.legend()
# time vs. vy
plt.subplot(2,2,4)
plt.plot(t,vy,'go',label='Velocity (Y)')
plt.title('Time vs VY')
plt.xlabel('Time')
plt.ylabel('VY')
plt.legend()
```

This code then output this plot:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/91c86104-877a-4873-9a25-77f65376958d)


# Exploring Arrange

For this part the main goal was to Make a graph of y vs x for different starting angles.

*use the following values, and make a loop to run through the different values of theta
```
theta0_deg = np.arange(15,90,15)
```


Below is the function i wrote for this problem and the plot associated 

```python
#
plt.figure(figsize=(10,10))
v = 100
theta0_deg = np.arange(15,90,15)
for i in range(len(theta0_deg)):
  theta0 = np.radians(theta0_deg)
  v0x = v * np.cos(theta0[i])
  v0y = v * np.sin(theta0[i])
  t1, x1, y1, vx1, vy1 = calculate(x0,y0,v0x,v0y,dt,myB2,m)
  plt.plot(x1,y1,label=f'Starting Angle: {theta0_deg[i]}$\degree$')
plt.title('X Position vs Y Position With Different Initial Angles')
plt.xlabel('Position In The X Direction')
plt.ylabel('Position In The y Direction')
plt.legend()
```

This is the plot:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/072b9b96-e79a-40f4-8964-eafaeaaccfad)

## Summary Questions

* How does the range vary with the initial angle of the projectile?

From the plot you can see that the larger and smaller initial angles have the range low from the initial start. This is because most of the force on the object is towards going upwards and against gravity for the larger angle. For the smaller angles it has a projectile path shorter than its optimum and can't travel to its full potential which is 30 degrees. If the projectiles were on solid ground with no elevation, the 45 degree angle would have the furthest range and you can see that in the plot.  

* Compare the range values for with and without air resistance.

If air resistance was involved in this problem the ranges would still be proportionally right but the ranges will be way smaller. To clarify, the 30 degree angle projectile will still be the furthest in range but instead of going 400 meters it will go maybe about 200 while the rest is behind it. 

