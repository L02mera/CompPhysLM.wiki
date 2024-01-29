#Goal Of The Lab

The goal for this lab was to learn the very important lessons on how to visualize data from files and working with them in plots or functions.

#Summary



#Modulos

```python
# create your function here
def oddeven(x):
  if type(x) != int:
    print('please enter an integer')
  elif x%2 == 1:# using modulo for the first time to see which is even or not
    print("Thats a odd...")
  elif x%2 == 0:
    print("even steven")
```

#Plotting From A File

```python
!wget http://www-personal.umich.edu/~mejn/cp/data/stars.txt

star_data = np.loadtxt('stars.txt')
# set the first column equal to temp in Kelvin
temp = star_data[:,0]

# set the second column equal to magnitude
mag = star_data[:,1]

# open a figure
plt.figure(figsize=(7,6))
plt.title('Star plot')
# use the plt.plot command to plot magnitude versus temperature
# plot the points using blue stars
# set alpha=.2 so you can see the points better
plt.plot(temp,mag,'b*',alpha=.2)

# limit the x range uto (0,13000) using plt.xlim()
plt.xlim(0,13000)

# limit the x range uto (-5,20) using plt.ylim()
plt.ylim(-5,20)

# invert the x axis so that high lumonisities are on the left
ax = plt.gca()
ax.invert_xaxis()

# invert the y axis because magnitudes are weird in that
# brighter objects have lower magnitudes
ax.invert_yaxis()

# label your x and y axis
plt.xlabel('Magnitude')
plt.ylabel('Temperature')
# the sequence in the lower left is white dwarfs
# add a text label to show where the white dwarfs are
# using plt.text()  (use help(plt.text) to learn how to use it.)
plt.text(12000,18, 'This is where the white dwarfs are\nbelow 10(temp) and after the 4,000(magnitude)')

# the sequence around T=5000 and magnitude=0 are giants
# add a label to show where the giants are using plt.text()
plt.text(5000,0, 'This is where the giants are')

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/241e9c10-9ce3-41f4-b363-78217c490dd1)


# plot again using the scatter plot command,
# and color code by the temperature of the star
# note that c=mycolor is how you add color to the scatter plot.
plt.figure(figsize=(10,6))
plt.scatter(temp,mag,c=temp) # In this line we used the c variable to alter the color of every point to correnspond to its temperature
plt.xlim(0,13000)
plt.ylim(-5,20)
ax = plt.gca()
ax.invert_xaxis()
ax.invert_yaxis()
cb = plt.colorbar()
cb.set_label('Temperature (K)')

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/89916512-122d-4719-9305-62870ddd8fd7)
```

#Polar Plot

```python
# create an array of radial values, r, that range from 0 to 2 with 200 steps
r = np.arange(0, 2, 0.01)
# create an array of angles, theta, that is 2*np.pi*r
theta= 2*np.pi*r
# the main plotting commands are in place below
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
ax.plot(theta, r)
ax.set_rmax(2)
ax.set_rticks([0.5, 1, 1.5, 2])  # Less radial ticks
ax.set_rlabel_position(-22.5)  # Move radial labels away from plotted line
ax.grid(True)

ax.set_title("A line plot on a polar axis", va='bottom')
plt.show()

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/e8c575b0-8edf-4dbe-bce3-965d0864894e)


# make another polar plot showing sine and cosine of theta
# let theta range from zero to 2 pi, with 200 steps

theta = np.linspace(0,2*np.pi,200)
r = np.sin(theta)

fig, ax = plt.subplots(subplot_kw={'projection': 'polar'},figsize=(6,6))

ax.plot(theta, r)

# enter code to plot cos(theta)
theta2 = np.linspace(0,2*np.pi,200)
r2 = np.cos(theta)

fig, ax = plt.subplots(subplot_kw={'projection': 'polar'},figsize=(6,6))

ax.plot(theta2, r2)

ax.set_rticks([0.25, .5, .75,1])  # Less radial ticks
ax.grid(True)

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/2ef08085-84e4-417c-ae8b-e788ae15f0a7)

```

#Displaying A Image

```python
##########
```

#Fitting A Straight Line

```python
##########
```

#Histograms

```python
##########
```

#Multi-Panel Plot

```python
##########
```
