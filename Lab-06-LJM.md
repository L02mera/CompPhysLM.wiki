# Goal

The goal for this lab was to model the motion of a planet orbiting a star.  We started by writing the code in such a way that it can be easily adapted to model other 2-body systems just like the sun and earth. 

# Summary

In class, we reviewed the units that we will use in the lab, namely our distances will be in Astronomical Units (AU, where 1 AU is the mean distance between the Earth and Sun), and our time will be measured in years. First thing we did was import the necessary modules like usual and then proceeded to start off with the functions to do the math for us. The first function made was the initialize function to have the arrays set to the correct amount of index for all of the calculation to go to. Then the Distance function to find out what a AU is to set the units for the output plots. Then we coded up the calculate function to calculate the position of the sun with its velocity and Radius. We then created a function to have these plots plot in one fell swoop and called it "Make_plots". We then created the final function called the "main" function to call all of the previous function in one so we can also do everything in one fell swoop. We set the Initial variables and then called the main function for different scenarios and change the initial velocities and see what that did to Earth. We then configure it so the Eulor's Method would have a role in the output and we found out that the Eulor's method was not the correct way to calculate the right planetary motion. 


# Initialize function

* The Input Is
  * initial x position, $x_0$
  * initial y position, $y_0$
  * initial x velocity, $v_{0x}$
  * initial y velocity, $v_{0y}$
  * total time, $tmax$
  * time step, $dt$

* The function would:
  *  calculate the number of time steps
  ```
  nsteps = int(tmax/dt)
  ```
  * create the time, x, y, vx, vy arrays using `np.zeros`
  * set the first value of the x array to $x_0$
  * set the first value of the y array to $y_0$
  * set the first value of the vx array to $v_{0x}$
  * set the first value of the vy array to $v_{0y}$

* The function should return the following arrays *in this order*:
  * time array
  * x position array
  * y position array
  * x velocity array
  * y velocity array

My Code:
```python
# write your initialize function here
def initialize(x0,y0,v0x,v0y,tmax,dt):
  nsteps = int(tmax/dt)
  x = np.zeros(nsteps)
  y = np.zeros(nsteps)
  vx = np.zeros(nsteps)
  vy = np.zeros(nsteps)
  time = np.zeros(nsteps)
  x[0] = x0
  y[0] = y0
  vx[0] = v0x
  vy[0] = v0y
  return time, x, y, vx, vy
```

# Distance Function

This function will calculate the distance between the Earth and Sun given the Earth's x and y positions.  We assumed throughout that the Sun is located at $x=0, y=0$, and that the Sun does not move.

* Input would be
  * x position, $x$
  * y position, $y$

* The function will:
  *  calculate the distance between the Earth and Sun
  ```
  r = np.sqrt(x**2 + y**2)
  ```


* The function will return:
  * the distance $r$

My Code:
```python
# write your distance function here
def distance(x,y):
  r = np.sqrt(x**2 + y**2)
  return r
```

# Calculate function

* The Input
  * time array, $time$
  * x position, $x$
  * y position, $y$
  * x velocity, $v_{x}$
  * y velocity, $v_{y}$
  * time step, $dt$
  *The argument **cromer** that has a default value of ```True```

* The function would then:
  * calculate vx, vy, and time
  * if ```cromer=True```, use the Euler-Cromer method to calculate x and y
  * if ```cromer=False```, use the Euler method to calculate x and y

* The function should return the following arrays *in this order*:
  * time array
  * $x$ position array
  * $y$ position array
  * $v_{x}$ velocity array
  * $v_{y}$ velocity array

My Code:
```python
# write your calculate function
def calculate(time,x,y,vx,vy,dt,cromer=True):
  for i in range(1,len(time)):
    r = distance(x[i-1],y[i-1])
    vx[i] = vx[i-1]+(-(4*np.pi**2)/(r**3))* x[i-1]*dt
    vy[i] = vy[i-1]+(-(4*np.pi**2)/(r**3))* y[i-1]*dt
    time[i] = time[i-1]+dt
    if cromer == True:
      x[i] = x[i-1] + vx[i]*dt
      y[i] = y[i-1] + vy[i]*dt
    else:
      x[i] = x[i-1] + vx[i-1]*dt
      y[i] = y[i-1] + vy[i-1]*dt
  return time , x , y , vx , vy
```

# Make_plots Function

* The Input
  * time array, $time$
  * x position, $x$
  * y position, $y$
  * x velocity, $v_{x}$
  * y velocity, $v_{y}$


* The function would:
  * set the figure size to (15,4)
  ```python
  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)
  ```
  * use the ```plt.subplot``` command to make a plot with one row and three columns.
  * plot y vs x in the first panel using scatter, and color the points using the time array.  The following code snippet should help.  Note: we are using ```plt.axis('equal')``` so that the x and y axes are on the same scale.  This will make a circle look like a circle.
  ```
  plt.scatter(x,y,c=time,s=10)
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')
  ```
  * plot x, y, and the radius (```r = np.sqrt(x**2+y**2) ```) vs time in the second plot.
  * plot vx, vy, and the magnitude of the total velocity  (```v = np.sqrt(vx**2+vy**2) ```) vs time in the third plot.
  * be sure to label the axes in each plot, and use the correct units.
  * add a legend to the second and third panels.

* The function will not return anything if done right

My Code:
```python
# write your make_plots function here
def make_plots(time,x,y,vx,vy):
  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)
  plt.subplot(1,3,1)
  plt.scatter(x,y,c=time,s=10)
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')


  plt.subplot(1,3,2)
  plt.scatter(time,x,c='c',s=10,label='Position X')
  plt.scatter(time,y,c='k',s=10,label='Position Y')
  plt.scatter(time,distance(x,y),c='y',s=10,label='Radius')
  plt.ylabel('Position (AU)')
  plt.xlabel('Time')
  plt.legend()



  v = np.sqrt(vx**2+vy**2)
  plt.subplot(1,3,3)
  plt.scatter(time,vx,c='g',s=10,label='Velocity x')
  plt.legend()
  plt.scatter(time,vy,c='b',s=10,label='Velocity y')
  plt.legend()
  plt.scatter(time,v,c='r',s=10,label='Magnitude')
  plt.ylabel('Velocity($Rad/Sec$)')
  plt.xlabel('Time (Yrs)')
  plt.legend()
```

# Main Function

* The Input
  * initial x position, $x_0$
  * initial y position, $y_0$
  * initial x velocity, $v_{0x}$
  * initial y velocity, $v_{0y}$
  * total time, $tmax$
  * time step, $dt$
  * optional argument **cromer** that has a default value of ```True```

* The function would:
  * call **initialize**
  * call **calculate**
  * call **make_plots**


* The function would return the following arrays *in this order*:
  * time array
  * $x$ position array
  * $y$ position array
  * $v_{x}$ velocity array
  * $v_{y}$ velocity array

My Code:
```python
# write your main function here
def main(x0,y0,v0x,v0y,tmax,dt,cromer=True):
  time, x, y, vx, vy = initialize(x0,y0,v0x,v0y,tmax,dt)

  time , x , y , vx , vy = calculate(time,x,y,vx,vy,dt,cromer)

  make_plots(time,x,y,vx,vy)

  return time , x , y , vx , vy
```

# Running The Program

When running the Main function we need to set initial values for the functions to use. The Code also makes the plots. 

My Code:
```python
x0 =  1# initial x position in AU
y0 =  0# initial y position in AU
v0x =  0# initial x velocity in AU/yr
v0y =  2*np.pi# initial y velocity in AU/yr
tmax = 1# time in years
dt = .01# time step in years


# call main
time , x , y , vx , vy = main(x0,y0,v0x,v0y,tmax,dt)
```

The Plots for this Scenario is:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/0a462839-64b3-4920-bcde-ac595663f67b)

## Question 1

Describe the Earth's orbit.  How does the radius change with time?  How does the magnitude of the velocity or speed change with time?

from looking at the plot for earths orbits you can sort of see from the magnitude value have a little curve to it. that's from the earth moving a little further away from the sun when the earth is at its peak in the oval shaped orbit. Earth's orbit may look circular but it has a little shift to the oval shape so that is why the magnitudes changes. from the velocity magnitude you can see its the same as the position radius due to the fact that velocity acts the same as the radius in this scenario to its oval ish shape orbit.

# Modifying the initial velocity

What if the Earth's velocity suddenly increased?  Would its orbit change?  If so, how? This is a question that is challenging to solve analytically, but we can easily solve it numerically.

In this scenario we will adjust `tmax` so that the planet completes at least one full orbit.

My Code:
```python
# write your code here to increase the initial velocity by one

x0 =  1# initial x position in AU
y0 =  0# initial y position in AU
v0x =  0# initial x velocity in AU/yr
v0y =  2*np.pi+1# initial y velocity in AU/yr
tmax = 1.89464# time in years
dt = .01# time step in years


# call main
time , x , y , vx , vy = main(x0,y0,v0x,v0y,tmax,dt)
```

This code plots:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/45a39c43-660b-45da-998b-6b4ef1ffe80f)


## Decreasing Initial Velocity
```python
v0y = 2*np.pi - 1
```

My Code:
```python
# write code to decrease initial velocity by one
x0 =  1# initial x position in AU
y0 =  0# initial y position in AU
v0x =  0# initial x velocity in AU/yr
v0y =  2*np.pi-1# initial y velocity in AU/yr
tmax = .69# time in years
dt = .01# time step in years


# call main
time , x , y , vx , vy = main(x0,y0,v0x,v0y,tmax,dt)
```

This Then Plots:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/8c5940c2-593e-471d-ae03-755ed3219a32)

## Question 2

* Describe what happens to the Earth's orbit when you increase the initial velocity.  Describe how the distance between the Earth and Sun changes with time.  Describe how the Earth's speed changes with time. What is the relationship between speed and distance from the Sun?

Earth needed more time to go around the now bigger orbit that was caused from the higher velocity. the higher velocity the bigger the orbit gets which means the earth needs more time to travel around the larger orbit

* Describe what happens to the Earth's orbit when you decrease the initial velocity. Describe how the distance between the Earth and Sun changes with time.  Describe how the Earth's speed changes with time. What is the relationship between speed and distance from the Sun?

when initial velocity was decreased, earths orbit got smaller than its original size and took less time to go around once. the slower it went the smaller the orbit is to the earth and the shorter path it has to make. It has a interesting relationship with each other but when one thing changes then other other change as well.

* Kepler's 1st Law states that the planets orbit the Sun in elliptical orbits, with the Sun at one of the foci.  Are your modeling results consistent with Kepler's 1st Law?  What determines if a planet or other solar system body orbits in a circular or elliptical orbit?

Yes, from what the graph/plot showed earth may seem like a circular orbit but has a little bit of a elliptical shape to it. For the most part it is circular. to determine this we would have to see its distance to the sun compares to the y and x variable. the more uneven the values are then the most likely the orbit is a elliptical.

* Kepler's 2nd Law states that planets sweep out equal area in equal time.  This means that planets travel faster when they are closer to the Sun, and slower when they are further from the Sun.  Are your modeling results consistent with Kepler's 2nd Law?

Yes, because the plots we modeled is about the position and velocity with respect to time and when configuring the initial velocity you can see that the radius and magnitude velocity have spiked because the planet would move slower which means it would be a elliptical.  

# Stability of the Orbital Model

Increase the total time to 2, 3, and 4 years. The initial velocity would still be  ```v0y = 2 np.pi```.

```python
x0 =  1# initial x position in AU
y0 =  0# initial y position in AU
v0x =  0# initial x velocity in AU/yr
v0y =  2*np.pi# initial y velocity in AU/yr
tmax = 2# time in years
dt = .01# time step in years


# call main
time , x , y , vx , vy = main(x0,y0,v0x,v0y,tmax,dt)



x0 =  1# initial x position in AU
y0 =  0# initial y position in AU
v0x =  0# initial x velocity in AU/yr
v0y =  2*np.pi# initial y velocity in AU/yr
tmax = 3# time in years
dt = .01# time step in years


# call main
time , x , y , vx , vy = main(x0,y0,v0x,v0y,tmax,dt)




x0 =  1# initial x position in AU
y0 =  0# initial y position in AU
v0x =  0# initial x velocity in AU/yr
v0y =  2*np.pi# initial y velocity in AU/yr
tmax = 4# time in years
dt = .01# time step in years


# call main
time , x , y , vx , vy = main(x0,y0,v0x,v0y,tmax,dt)
```

This Code Then Plots These 3 Plots:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/23eb2907-69f1-4077-948f-1ed50e493176)

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/17408bed-b7ea-4fcb-aefc-37b254ae3cf3)

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/afe8aef0-dbec-4fe1-9233-60aa5e9d9bb1)


## Question 3

* Does the orbit stay stable?  If the orbit stays stable, then the points from multiple orbits will fall on top of each other.

Yes, it does stay stable in the sense of the radius of it changing only due to time and no spike from the position of velocity magnitude and it's a complete circle.

# Euler vs Euler-Cromer Method

Using the Euler method instead of the Euler-Cromer method. tmax will be 4 years to see if and how the orbit changes with time.

```python
x0 =  1# initial x position in AU
y0 =  0# initial y position in AU
v0x =  0# initial x velocity in AU/yr
v0y =  2*np.pi# initial y velocity in AU/yr
tmax = 4# time in years
dt = .01# time step in years


# call main
time , x , y , vx , vy = main(x0,y0,v0x,v0y,tmax,dt,False)
```

This Code Then Plots:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/f59c0ff8-135d-46dd-be8b-4655a957d376)


## Question 4

* does orbit stay stable when using the Euler method?

No, this throws the planet completely off course and makes a open spiral and is not a complete orbit

* describe what happens to the radius and speed over time.  What does this imply about the total energy of our Earth-Sun model?

spead decreases as it gets awat from the star and the position goes further and further away. this implies that the earth sun model is a perfect orbit and is luckily not getting blown away.

* are your results consistent with what we observed when using the Euler method to model the simple harmonic motion of a mass on a spring?

it had sort of the same error with the simple harmonic motion lab but same error in the long run.  

* is the Euler method appropriate to use when modeling planetary motion?

definitely not

# Adapt your model


Using the code to model the motion of another planet. I did Saturn for my code

| Planet | Orbital Radius (AU) |
|-------|---------|
| Venus | 0.72 |
| Mars | 1.52 |
| Jupiter | 5.20 |
| Saturn | 9.54 |
| Uranus | 19.19 |
| Neptune | 30.06 |

My Code:
```python
x0 =  9.54# initial x position in AU
y0 =  0# initial y position in AU
v0x =  0# initial x velocity in AU/yr
v0y =  ((2*np.pi * 9.54) / (29.4))# initial y velocity in AU/yr
tmax = 29.4# time in years
dt = .01# time step in years


# call main
time , x , y , vx , vy = main(x0,y0,v0x,v0y,tmax,dt)
```

This Then Plots:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/44aeaf05-b5bf-40c5-89f5-4d3cab9427b0)



