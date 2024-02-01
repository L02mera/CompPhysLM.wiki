# Goal Of The Lab

The goal for this lab was to learn the very important lessons on how to visualize data from files and working with them in plots or functions.

# Summary

During this lab we started off learning the basics for modulo and using it for the first time in a function to identify odd or even numbers. After doing this, we then went on to taking a text file with data and used it to plot graphs to visualize. We then started to get into polar plot and plotted graphs that involved theta and trig functions in a different way using polar coordinates. After this, we got into displaying a image on a figure and we had to upload a random image to a figure and in te "Displaying Image" section of this wiki you can see a picture of the dog I put in the figure. In the next section of the colab we learned how to set a fitted straight line on a plot which you can see below. After this we learned how to create and configure histogram graphs, while the input is random from a random tool integrated in the plot code you can see below. We then got into using subplot and learning the basics of it to plot 4 different plots in one figure and combining 3 function in the last plot showcased below as well. Lastly we were able to look at a little snippet of 3d graph. 

# Modulos
basic lesson on modulo in a function:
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

# Plotting From A File
"!wget" is used to download the data and used for the plot below:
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
```
![image](https://github.com/L02mera/CompPhysLM/assets/135058438/241e9c10-9ce3-41f4-b363-78217c490dd1)

```python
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
```
![image](https://github.com/L02mera/CompPhysLM/assets/135058438/89916512-122d-4719-9305-62870ddd8fd7)


# Polar Plot
Using polar coordinates in a function to create a plot:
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
```
![image](https://github.com/L02mera/CompPhysLM/assets/135058438/e8c575b0-8edf-4dbe-bce3-965d0864894e)

```python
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
```
![image](https://github.com/L02mera/CompPhysLM/assets/135058438/2ef08085-84e4-417c-ae8b-e788ae15f0a7)


# Displaying A Image

```python
# we will use the image reader from matplotlib
# (there are other options - feel free to google)
# enter the image name below
myimage = image.imread("Siena_Obs_3.jpg")

plt.imshow(myimage)
```
![image](https://github.com/L02mera/CompPhysLM/assets/135058438/e1d99f43-c096-4d5f-be5e-51676e8691a7)
```python
# code to plot your second image here
my2image = image.imread("dawg.jpeg")
plt.imshow(my2image)
```
![image](https://github.com/L02mera/CompPhysLM/assets/135058438/39b460cc-3d49-4d53-bbcd-4c0daaae1d80)

# Fitting A Straight Line

```python
!wget http://www-personal.umich.edu/~mejn/cp/data/millikan.txt
# enter your code here
# first create a series of comments to describe what your code will do
# then develop the code
millikan = np.loadtxt('millikan.txt') #taking in the data
Hertz = millikan[:,0] #x value data from the data file
Volts = millikan[:,1] #y value data from the data file
c = np.polyfit(Hertz,Volts,1)
h = 6.626*10**-34
e = 1.6*10**-19
xline = np.linspace(5.4874e+14,1.184e+15,100) #line spacing the data to fit in the figure
yline = np.polyval(c,xline)
plt.plot(xline,yline) # the blue line functions
plt.plot(Hertz,Volts,'k*') # the black stars
print(f"planck constant for this problem is: {h} and the work function is: {c[1]}")
```
![image](https://github.com/L02mera/CompPhysLM/assets/135058438/fecb11e0-9e87-4a6b-8f64-3d43da56120b)

# Histograms

```python
plt.figure(figsize=(8,6))

gauss_values = np.random.normal(size=2000000)
plt.hist(gauss_values)
print("average value = {:.2f}".format(np.mean(gauss_values)))
print("the STD = {:.2f}".format(np.std(gauss_values)))

# add code to plot a vertical line at the average
# use plt.axvline()
plt.axvline(np.mean(gauss_values),linewidth=4,color='r')

# add code to plot dotted vertical lines at
# average + std
plt.axvline(np.mean(gauss_values) + np.std(gauss_values),linewidth=4,color='g',linestyle='--')
# average - std
plt.axvline(np.mean(gauss_values) - np.std(gauss_values),linewidth=4,color='y',linestyle='--')

# once your figure is set, try increasing the sample size
# what happens to the mean and std as the sample size increases?
#the STD stays around the number 1 while the average hardly changes from just looking at the graph
```
![image](https://github.com/L02mera/CompPhysLM/assets/135058438/a8861121-82ef-447f-8ca1-e87701007620)

# Multi-Panel Plot

```python
# Your code here
plt.subplot(2,2,1)
theta1 = np.linspace(0,2*np.pi,100) #
plt.plot(theta1,np.sin(theta1))

plt.subplot(2,2,2)
theta2 = np.linspace(0,2*np.pi,100)
plt.plot(theta2,np.cos(theta2))

plt.subplot(2,2,3)
theta3 = np.linspace(0,2*np.pi,100)
plt.plot(theta3,np.tan(theta3))

plt.subplot(2,2,4)
plt.plot(theta1,np.sin(theta1))
plt.plot(theta2,np.cos(theta2))
plt.plot(theta3,np.tan(theta3))
```
![image](https://github.com/L02mera/CompPhysLM/assets/135058438/294ac16c-e86a-45f1-b9a2-d474f8cee551)
