# Goal

The goal of today's lab is to develop some intuition for Fourier transforms with the basic idea of the fourier transform is that almost all functions can be written as the sum of cosine and sine functions.


# Summary



# Imports

```python
# import numpy and matplotlib modules
import numpy as np
from matplotlib import pyplot as plt
```

# Summing cosine functions

The general form on a cosine function is:

$$ f(t) = A cos(\omega t + \phi) $$

For the first part I made 3 different cosine functions over the range $0 < t < 4$

* time array that goes from $0 < t < 4$ with 100 steps
* angular frequencies: $\omega = [\pi,2\pi,4\pi]$
* amplitudes: $A = [0.5, 1, 0.75]$
* phase shifts: $\phi = [\pi/2,\pi,3\pi/2]$
* graphs the individual curves and the sum of the three cosine functions.

For this my code was:

```python
# use linspace to set up time array called t
t = np.linspace(0,4,100)
# set up the three cosine curves
Ang_F = [np.pi,2*np.pi,4*np.pi]
A = [0.5,1,0.75]
Phase = [np.pi/2,np.pi,3*np.pi/2]
```

Then Creating the plot with this code:
```python
# create your graph here
func1 = A[0]*np.cos(Ang_F[0] * t + Phase[0])
func2 = A[1]*np.cos(Ang_F[1] * t + Phase[1])
func3 = A[2]*np.cos(Ang_F[2] * t + Phase[2])
func4 = func1 + func2 + func3

plt.figure(figsize=(9,20))
plt.subplot(4,1,1)
plt.plot(t,func1,label= 'Function 1')
plt.xlabel("X values")
plt.ylabel("Y values")
plt.legend()
plt.title('Function 1')

plt.subplot(4,1,2)
plt.plot(t,func2,label= 'Function 2')
plt.xlabel("X values")
plt.ylabel("Y values")
plt.legend()
plt.title('Function 2')


plt.subplot(4,1,3)
plt.plot(t,func3,label= 'Function 3')
plt.xlabel("X values")
plt.ylabel("Y values")
plt.legend()
plt.title('Function 3')

plt.subplot(4,1,4)
plt.plot(t,func4,label= 'Sum Of Function')
plt.xlabel("X values")
plt.ylabel("Y values")
plt.legend()
plt.title('Sum of the Functions')
```

which this then plots this:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/e07e8c96-a1c5-4c12-b76f-cee3c3068096)

# Fourier Transform

this part required us to use numpy's fft function to compute the Fourier transform of my summed wave.

```python
from numpy.fft import fft
Y0 = fft(func4)
```

Using the fft function in numpy i then wrote this code:

```python
# get the FFT of the summed wave
# save the output into the variable Y


#######################################################
## the following code will help convert the output from
## fft into a result we can interpret
#######################################################

n=len(t)

power = np.abs(Y0[1:int(n/2)])/(n/2+1)# the power

# the following code converts the time array to a frequency array
TMAX = (t[1]-t[0])*(n-1)
df = 1/TMAX # this is the lowest frequency we can sample
frequency=np.arange(int(n/2))*df


# create a figure showing power versus frequency
# label the axes
# add a grid using plt.grid()
plt.plot(frequency[0:-1],power)
plt.grid()
plt.xlabel("Frequencies (Hz)")
plt.ylabel("Power(W)")
plt.title('Power Versus Frequency')
```

this then plots this:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/1cd89d8e-6ad2-4865-94f4-310795616fdc)

## Interpreting My Results


* Which frequencies have a significant amplitude (coefficient > 0.10)?

Frequencies that have amplitude coefficient > 0.10 are the frequencies from 0 to 2 Hz which has 3 peaks from the first plot

* How do these frequecies relate to the frequencies of the three waves that you used to create ```sumwave```?

***WIKI WRITE UP***

* How does the amplitude of the Fourier coefficients relate to the amplitude of the three cosine waves that were summed to create ```sumwave```?

***WIKI WRITE UP***


# Analyzing the Periodicity in Sunspots

The data file ```sunspots.txt``` has the observed number of sunspots for each month since January 1749!  

The file contains two columns of numbers: the month and the number of sunspots.

* I Retrieved the file using wget
```!wget http://www-personal.umich.edu/~mejn/cp/data/sunspots.txt```
* Then I Read in the file
* Then I Made a plot of the number of sunspots versus month.
* Estimate the period of the sunspot cycle from your graph.

Around 120 months

```python
# wget command here
!wget http://www-personal.umich.edu/~mejn/cp/data/sunspots.txt
```

Loading in the File:

```python
# code to read in file
dat = np.loadtxt('sunspots.txt')
# save the month as month and the number of sunspots as nspots
xdat = dat[:,0]
ydat = dat[:,1]
```

Plotting the data:
```python
# make your graph here
plt.plot(xdat,ydat)
plt.xlabel("Time (Months)")
plt.ylabel("Sunspots")
plt.title('Sunspots Versus Time')
```

the plot made was:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/963cf9ea-08da-486a-883f-11ccdfdbe14a)

## Analyze the sunspots using a Fourier Transform

Using the `fft` function to analyze the periodicity of the number of sunspots.

```python
# run fft on nspots
Y1 = fft(ydat)

nspots=len(xdat)

power = np.abs(Y1[1:int(nspots/2)])/(nspots/2+1)# the power

# the following code converts the time array to a frequency array
TMAX = (xdat[1]-xdat[0])*(nspots-1)
df = 1/TMAX # this is the lowest frequency we can sample
frequency=np.arange(int(nspots/2))*df


# create a figure showing power versus frequency
# label the axes
# add a grid using plt.grid()
plt.plot(frequency[0:-1],power)
plt.grid()
plt.xlabel("Frequencies (Hz)")
plt.ylabel("Power(W)")
plt.title('Power Versus Frequency')
```

this then plots:
+
![image](https://github.com/L02mera/CompPhysLM/assets/135058438/b85827c1-3c80-47fc-890b-a07241fe169c)




