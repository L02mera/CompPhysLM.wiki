# Goal

The goal of today's lab is to develop some intuition for Fourier transforms with the basic idea of the fourier transform is that almost all functions can be written as the sum of cosine and sine functions.


# Summary

In this lab, we explored the application of Fourier transforms in analyzing musical signals to understand their frequency components and characteristics. By generating composite waveforms from summed cosine functions with varying frequencies, amplitudes, and phase shifts, we gained insight into the decomposition of complex signals into simpler sinusoidal components. Analyzing the frequency spectra of trumpet and piano signals revealed distinct sound characteristics, with the trumpet exhibiting a dominant fundamental frequency and pronounced harmonics indicative of its bright and piercing sound, while the piano displayed a more balanced distribution of harmonics, suggesting a richer and more resonant tone. Fourier transform results enabled us to identify the musical notes played by each instrument, with the trumpet producing a C6 note and the piano playing a C5 note. Additionally, analysis of sunspot data showcased the versatility of Fourier transforms in detecting periodic patterns and trends in real-world datasets. Overall, this lab provided valuable insights into the application of Fourier transforms in signal analysis, highlighting their importance in understanding the complex frequency content of musical signals and other phenomena.

# Imports

```python
# import numpy and matplotlib modules
import numpy as np
from matplotlib import pyplot as plt
```

# Summing cosine functions
The task involves generating three cosine functions over the time range \(0 < t < 4\), each with different angular frequencies, amplitudes, and phase shifts. Specifically, the time array is created to span from \(0\) to \(4\) with \(100\) steps. Three sets of parameters are defined: angular frequencies \( $\omega = [\pi, 2\pi, 4\pi]$ \), amplitudes \( $A = [0.5, 1, 0.75]$ \), and phase shifts \( $\phi = [\pi/2, \pi, 3\pi/2]$ \). These parameters are used to define the individual cosine functions. Subsequently, the code plots each individual cosine curve along with the sum of the three cosine functions. This visualization allows for the comparison of the individual components and their combined effect on the overall waveform.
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

The significant frequencies observed in the Fourier transform of the sum wave correspond to the frequencies of the three individual cosine functions used to create it, namely π/T, 2π/T, and 4π/T. This relationship reaffirms the fundamental principle of Fourier analysis, demonstrating that complex signals can be decomposed into simpler sinusoidal components, each contributing to distinct frequency peaks in the spectrum. Thus, the frequencies identified in the Fourier transform directly relate to the angular frequencies of the constituent cosine waves, providing insight into the frequency content of the composite waveform.

* How does the amplitude of the Fourier coefficients relate to the amplitude of the three cosine waves that were summed to create ```sumwave```?

The amplitude of the Fourier coefficients reflects the contribution of each frequency component to the overall signal. In the case of the three cosine waves summed to create ```sumwave```, the amplitudes of the Fourier coefficients would be proportional to the amplitudes of the individual cosine waves, indicating their respective magnitudes and contributions to the composite waveform.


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

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/b85827c1-3c80-47fc-890b-a07241fe169c)


Then doin the next thing:

```python
# copy code from part 2 to convert the output of fft
Y2 = fft(ydat)

n1=len(xdat)

power = np.abs(Y2[1:int(n1/2)])/(n1/2+1)# the power

# the following code converts the time array to a frequency array
TMAX = (xdat[1]-xdat[0])*(n1-1)
df = 1/TMAX # this is the lowest frequency we can sample
frequency=np.arange(int(n1/2))*df

# convert the frequency to period: period = 1/frequency
period = 1/frequency[0:-1]

# plot the power versus period, rather than versus frequency
plt.plot(period/12,power,'bo')
plt.grid()
plt.xlabel("Period (Years)")
plt.ylabel("Power(W)")
plt.title('Power Versus Period')
plt.xlim(0,20)
```

This then plots:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/6697b791-67a0-4dfc-8dcb-e396eaa8dbb0)


Comparing the dominant period derived from Fourier coefficients with the estimated period from the graph of sunspot activity provides validation of the analysis. If these periods closely align, it suggests consistency between visual observations and mathematical findings. Furthermore, comparing the identified period with the known value of the solar cycle period offers additional confirmation of the accuracy of the Fourier analysis, reinforcing the reliability of the results.

# Square wave from cosine functions

Almost every wave can be represented as a series of sine/cosine functions. THe purpose of this is to create a square wave, the frequency and amplitudes of successive waves must decrease in a specific pattern. The basics of what you should do are listed in the cell below.

My code is below:

```python
T = 1# Period is 1 sec
a0 = 1 # no DC offset
w0 = 2*np.pi/T

t = np.linspace(0,4,300)
plt.figure(figsize = (10,10))
sumwave = np.zeros(len(t))
# try adding 50 sine functions together
for i in range(1,100,2):
  # compute a new sine function
  y = a0/i * np.sin(i*t*w0)
  # plot the sine versus time
  plt.plot(t,y)
  # add the new function to the sum
  sumwave += y
# plot the sumwave vs time
plt.plot(t,sumwave,'k',label='Sum Of The Sine Functions')
plt.xlabel('Time')
plt.ylabel('Y Values')
plt.title('Square Wave Function')
plt.legend()
```
this then made this plot:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/0e753201-9dd6-4486-ab33-3e041ed42c64)


#  Sound of Musical Instruments


* I used wget to download two sound files that represent the same note played on the piano and trumpet.
  * http://www-personal.umich.edu/~mejn/cp/data/piano.txt
  * http://www-personal.umich.edu/~mejn/cp/data/trumpet.txt

* I alos plotted both of the waveforms on the same figure with one column and two rows.

This is then what i got for my code:
```python
# wget files
!wget http://www-personal.umich.edu/~mejn/cp/data/piano.txt
!wget http://www-personal.umich.edu/~mejn/cp/data/trumpet.txt

# load files
piano = np.loadtxt('piano.txt')
trumpet = np.loadtxt('trumpet.txt')
```

to Visualizing this i then have:

```python
# plot the waveforms
plt.figure(figsize=(15,5))
plt.subplot(1,3,1)
plt.plot(piano,'k')
plt.xlabel('X')
plt.ylabel('Y')
plt.title('Piano')

plt.subplot(1,3,2)
plt.plot(trumpet,'y')
plt.xlabel('X')
plt.ylabel('Y')
plt.title('Trumpet')

plt.subplot(1,3,3)
plt.plot(piano,'k')
plt.plot(trumpet,'y')
plt.xlabel('X')
plt.ylabel('Y')
plt.title('Piano And Trumpet In One')
```

this then plotted:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/e35c9a9a-2de3-463d-b79e-42398237000a)


## Analyze the frequency spectrum

Then loaded piano and trumpet files through the `fft` function. Both waveforms were recorded at the industry standard rate of 44,100 samples per second.  This means we can calculate `Tmax` as:
```python
Tmax = len(piano)/44100 # Tmax in seconds
```

Then i coded up 
```python
# compute the Fourier transform
Y3 = fft(piano)
n2=len(piano)
power = abs(Y3)
TMAX = (len(piano))/44100 # max time in sec
df = 1/TMAX
freq=np.arange(int(n2/2))*df



Y4 = fft(trumpet)
n4=len(trumpet)
power2 = abs(Y4)
TMAX2 = (len(trumpet))/44100 # max time in sec
df2 = 1/TMAX2
freq2=np.arange(int(n4/2))*df2
```

```python
# convert the output from fft to a frequency spectrum
# plot power vs
plt.figure(figsize=(10,10))
plt.subplot(2,1,1)
plt.plot(freq,np.abs(Y3[0:n2//2]),label='Piano')
plt.grid()
plt.xlim(0,5000)
plt.xlabel('X')
plt.ylabel('Y')
plt.title('Piano')


plt.subplot(2,1,2)
plt.plot(freq2,np.abs(Y4[0:n4//2]),label='Trumpet')
plt.grid()
plt.xlim(0,5000)
plt.xlabel('X')
plt.ylabel('Y')
plt.title('trumpet')
```

which then plotted this:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/b3dd67cb-aba0-40a8-ac3b-33b4a23593fb)


**QUESTIONS**

* Discuss what one can conclude about the sound of the trumpet and piano based on their frequency spectra.

Based on their frequency spectra, the trumpet exhibits a prominent fundamental frequency with strong harmonics decaying at higher frequencies, indicative of its bright and piercing sound. In contrast, the piano's frequency spectrum displays a more evenly distributed set of harmonics across the spectrum, suggesting a richer and more balanced sound characterized by its resonant quality. The distinct patterns in their spectra highlight the unique tonal qualities and timbres associated with each instrument.

* Both instruments are playing the same musical note.  From your Fourier transform results, calculate what note they were playing.  (Hint: the musical note middle C has a frequency of 261 Hz.


C6 = trumpet

C5 = piano


* Is the note in the audible range?  You can test your answer here: https://www.szynalski.com/tone-generator/

yes

# Lab Part 2

## Imports

```python
# import pyplot and numpy
from matplotlib import pyplot as plt
import numpy as np
# import fft and ifft from numpy.fft
from numpy.fft import fft,ifft,rfft
```
