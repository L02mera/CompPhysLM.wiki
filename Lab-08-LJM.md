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

# FFT

This code was from the slides in class that was just copied onto the notebook

```python
# your function here
from cmath import exp,pi
def dft(y):
  """
  PARAMETERS
  y: array giving amplitude at evenly spaced time intervals

  RETURN
  c: fourier coefficients

  """
  # you can copy code from the slides
  N = len(y)

  c = np.zeros(N//2+1,complex)

  for n in range(N//2+1):
    for m in range(N):
      c[n] += y[m] * exp(-2j * pi * m * n/N)
  return c
```

In the lab, we constructed a composite cosine wave by summing individual cosine waves with different frequencies and amplitudes, then passed its amplitude values into a Discrete Fourier Transform (DFT) function. This allowed us to analyze the frequency spectrum of the composite wave. Comparing our DFT results with `numpy.fft.fft`, we ensured the accuracy of our implementation by validating its consistency with a widely-used library for Fourier analysis.

This was my code:

```python
# rebuild sum of 3 cosine waves here
om = np.array([np.pi,2*np.pi,4*np.pi])
Twave = 2*np.pi/om
print(Twave)
amp = [0.5,1,0.75]
phi = [np.pi/2,np.pi,3*np.pi/2]
phi = np.zeros(len(om))
t = np.linspace(0,4,100)
plt.figure()
sumwave = np.zeros(len(t))
for i,o in enumerate(om):
  y = amp[i]*np.cos(om[i]*t+phi[i])
  sumwave += y
  plt.plot(t,y,label=f"cos wave {i}")
plt.plot(t,sumwave,lw='3',color='k',ls='-',label='Sum',alpha=0.5)
plt.legend()
```

this is then what the coide plotted:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/24fa2a3a-0ac5-4b34-9214-5a3cfafa5a57)


as you can see the different waves in the plots and the you can sewe the sum of the waves from the lighjt grey line that is also labeled in the graph. 

```python
# pass your y array into your dft function
dft(y)
```

this code then showed what the functiuon did to my y values:

```python
array([ 7.50000000e-01+0.00000000e+00j,  7.61166329e-01+2.39206156e-02j,
        7.96851842e-01+5.01336685e-02j,  8.64781244e-01+8.17458955e-02j,
        9.83036284e-01+1.24186363e-01j,  1.19545451e+00+1.89341394e-01j,
        1.63232003e+00+3.11381698e-01j,  2.90889063e+00+6.50214092e-01j,
        3.61215007e+01+9.27442506e+00j, -2.95543288e+00-8.58632626e-01j,
       -1.31999210e+00-4.28891431e-01j, -8.10527278e-01-2.91807776e-01j,
       -5.64543090e-01-2.23518421e-01j, -4.20966952e-01-1.82168667e-01j,
       -3.27633052e-01-1.54172411e-01j, -2.62572376e-01-1.33787308e-01j,
       -2.14939974e-01-1.18164251e-01j, -1.78774099e-01-1.05726707e-01j,
       -1.50531372e-01-9.55301135e-02j, -1.27977031e-01-8.69731007e-02j,
       -1.09634279e-01-7.96539661e-02j, -9.44896920e-02-7.32937181e-02j,
       -8.18258529e-02-6.76922325e-02j, -7.11214563e-02-6.27019982e-02j,
       -6.19891908e-02-5.82117249e-02j, -5.41357411e-02-5.41357411e-02j,
       -4.73352513e-02-5.04069229e-02j, -4.14112582e-02-4.69718521e-02j,
       -3.62241055e-02-4.37874216e-02j, -3.16620012e-02-4.08184060e-02j,
       -2.76345469e-02-3.80356907e-02j, -2.40679814e-02-3.54149592e-02j,
       -2.09016338e-02-3.29357048e-02j, -1.80852435e-02-3.05804767e-02j,
       -1.55769123e-02-2.83342983e-02j, -1.33415218e-02-2.61842108e-02j,
       -1.13494993e-02-2.41189138e-02j, -9.57584756e-03-2.21284781e-02j,
       -7.99937432e-03-2.02041132e-02j, -6.60207875e-03-1.83379792e-02j,
       -5.36865825e-03-1.65230311e-02j, -4.28611089e-03-1.47528904e-02j,
       -3.34341386e-03-1.30217372e-02j, -2.53126280e-03-1.13242188e-02j,
       -1.84186066e-03-9.65537170e-03j, -1.26874713e-03-8.01055409e-03j,
       -8.06661922e-04-6.38538662e-03j, -4.51436532e-04-4.77569967e-03j,
       -1.99910468e-04-3.17748590e-03j, -4.98689731e-05-1.58685646e-03j,
       -1.69864123e-14+2.42351461e-14j])
```

From knowig this information i then had to compare the output from your function with the output from np.fft.fft
```python
# plot the frequency spectrum for both
np.fft.fft(y)

plt.figure(figsize=(12,4))
plt.subplot(1,2,1)
plt.plot(dft(y))

plt.subplot(1,2,2)
plt.plot(rfft(y))
```

which then printed out these 2 plots:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/15c72daf-4e93-4f8b-b42a-88aad0bb79ca)

which basically shows on the x-axis my x values after using the dft fuinction as well as the y values for the y-axis

After this i had to show the time of how long it takes the dft function to run by using %time
```python
%time dft(sumwave) 
```

this then printed out this:

```python
CPU times: user 15.2 ms, sys: 0 ns, total: 15.2 ms
Wall time: 17.7 ms
```

which basically tells you the speef of how the function took to get eh values. 

After this we then had to do the same but for the built in fft function and compare the speed to each other.

thuis then prints out this time for the fft built function:
```python
CPU times: user 36 µs, sys: 0 ns, total: 36 µs
Wall time: 40.8 µs
```

# The Inverse Fourier Transform

The process involves computing the inverse Fourier transform (ifft) of a summed cosine wave previously transformed using the Fast Fourier Transform (fft), aiming to compare it with the original wave. By plotting both waves on the same graph, with the original depicted by a solid line and the reconstructed wave by black circles, the comparison illustrates the fidelity of the ifft in recreating the original wave from its frequency components. 


```python
# your code here
Y1 = fft(sumwave)
ynew = ifft(Y1)
```
and
```python
# your plot here
plt.figure(figsize=(12,4))
plt.plot(t,ynew,'ko',label='ifft Of Sum Wave')
plt.plot(t,sumwave,label='Sum Wave')
plt.xlabel('Time (s)')
plt.ylabel('Amplitude')
plt.legend()
```

this 2 code cells then plots this:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/6cff3d72-2a02-481a-92ba-d0094640a236)

which as you can see that my functiona and the built in function in the colab is very similar indicated from the labels in the graphs. 

# Filtered Noise

The task involves developing a program to filter noise from an audio signal, achieved by constructing a sine or cosine function with a frequency of 1 Hz and adding two additional cosine functions with frequencies ten and fifteen times higher and amplitudes ten and fifteen times lower, respectively. These high-frequency waves are considered noise. The program includes a function called `filter_noise`, which takes the input wave and returns the cleaned function. Visual representations demonstrate the original wave, the Fourier components of both the original and cleaned signals, and the input and cleaned signals, showcasing the effectiveness of the noise filtering process.

My code:
```python
# Your code here to construct input signal
t = np.linspace(0,4,1000)
f = 1
cos1 = np.cos(2*pi*f*t)
cos2 = 1/10 * np.cos(2*np.pi*10*t)
cos3 = 1/15 * np.cos(2*np.pi*15*t)
sumwave = cos1+cos2+cos3
# plot the input signal
plt.plot(t,sumwave)
```
From my code this then plots the plot below:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/d0209810-0f89-4e33-ab9f-ec153063cbd8)

From the plot it is very similar to the provided demonstration plots given from the lab.

```python
def filter_noise(y,t,fmax=10):
  # take the fft
  y_fft = rfft(y)
  n=len(t)
  TMAX = (t[1]-t[0])*(n-1)
  df = 1/TMAX

  frequency = np.arange(int(n/2)+1)*df
  # filter noise - any frequencies above fmax
  for i in range(len(frequency)):
    if frequency[i] >= fmax:
      y_fft[i] = 0
  # take the ifft of the filtered wave
  yfiltered = np.fft.irfft(y_fft)
  # return results
  return yfiltered
```
```python
yfiltered = filter_noise(sumwave, t)

plt.plot(t,sumwave,lw = 1)
plt.plot(t,yfiltered,lw = 4, alpha=0.5)
```
Using this code above will than plot this figure below:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/28e6b969-22e0-4270-ae60-03a192e5df39)

From this plot and fromt he lab you cna see that this plot id the summwave of the original blue wave and is similar to the porefemce one given to us in the lab assignment. 

# Using Wav File

In this task, we aim to analyze how different combinations of waves, known as overtones, contribute to the diverse timbres produced by various musical instruments. We start by listening to and downloading .wav files of different instruments playing the same note, C4, which corresponds to a dominant wave of 262 Hz. These files are sourced from the University of Iowa musical instrument samples. By examining the overtones present in each instrument's sound, we can gain insights into the unique characteristics and timbres of different musical instruments.

```python
from IPython.display import Audio,display

#url='https://www.ee.columbia.edu/~dpwe/sounds/instruments/trumpet-C4.wav'
url='https://www.ee.columbia.edu/~dpwe/sounds/instruments/violin-C4.wav'
#url='https://www.ee.columbia.edu/~dpwe/sounds/instruments/flute-C4.wav'
#url='https://www.ee.columbia.edu/~dpwe/sounds/instruments/piano-C4.wav'

Audio(url=url)
```

then from this we than to download the wav files with the code below:

```python
!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/piano-C4.wav -O pianoC4.wav
!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/trumpet-C4.wav -O trumpetC4.wav
!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/violin-C4.wav -O violinC4.wav
!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/flute-C4.wav -O fluteC4.wav
```

## Reading In The Files

In this section, we focus on reading in a .wav file, a common audio format, for analysis. While there are multiple tools available for this task, we opt to utilize `scipy.io.wavfile`. However, it's worth noting the existence of alternative libraries such as `librosa`, which provides additional functionalities for audio processing and analysis. By utilizing these tools, we can effectively read in .wav files and proceed with further analysis, enabling us to explore the content and characteristics of audio data.

```python
from scipy.io import wavfile
import librosa

samplerate, signal = wavfile.read('violinC4.wav')

Audio(data=signal, rate=samplerate)
```

then with this code below we had to visulaize the code in a graph:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/358db557-9ede-44ae-aafe-d942b0771515)

Next we had to do the same but for all of the instruments and using subplot to plot it all

```python
# compare all 4 audio files in one figure with 4 rows and 1 column
############
## VIOLIN ##
############
sampleratev, signalv = wavfile.read('violinC4.wav')
Nv = len(signalv)
Tv = 1/sampleratev
tv = Nv/sampleratev
tv_array = np.arange(0,tv,Tv)

YV = fft(signalv)
TMAXv = (Tv)*(Nv-1)
dfv = 1/TMAXv
vfrequency = np.arange(int(Nv/2)+1)*dfv

###########
## PIANO ##
###########
sampleratep, signalp = wavfile.read('pianoC4.wav')
Np = len(signalp)
Tp = 1/sampleratep
tp = Np/sampleratep
tp_array = np.arange(0,tp,Tp)

YP = fft(signalp)
TMAXp = (Tp)*(Np-1)
dfp = 1/TMAXp
pfrequency = np.arange(int(Np/2)+1)*dfp

#############
## TRUMPET ##
#############
sampleratet, signalt = wavfile.read('trumpetC4.wav')
Nt = len(signalt)
Tt = 1/sampleratet
tt = Nt/sampleratet
tt_array = np.arange(0,tt,Tt)

YT = fft(signalt)
TMAXt = (Tt)*(Nt-1)
dft = 1/TMAXt
tfrequency = np.arange(int(Nt/2)+1)*dft

###########
## FLUTE ##
###########

sampleratef, signalf = wavfile.read('fluteC4.wav')
Nf = len(signalf)
Tf = 1/sampleratef
tf = Nf/sampleratef
tf_array = np.arange(0,tf,Tf)

YF = fft(signalf)
TMAXf = (Tf)*(Nf-1)
dff = 1/TMAXf
ffrequency = np.arange(int(Nf/2)+1)*dff
```

Plotting code:

```python
# plot the output from fft (plot power versus frequency) for all 4 instruments
plt.figure(figsize=(16,18))

plt.subplot(4,2,1)
plt.title('Violin')
plt.plot(tv_array,signalv)
plt.xlabel('time (sec)')
plt.ylabel('amplitude')

plt.subplot(4,2,2)
plt.plot(vfrequency[:Nv//2+1],np.abs(YV[:Nv//2+1]))


plt.subplot(4,2,3)
plt.title('Piano')
plt.plot(tp_array,signalp)
plt.xlabel('time (sec)')
plt.ylabel('amplitude')

plt.subplot(4,2,4)
plt.plot(pfrequency[:Np//2+1],np.abs(YP[:Np//2+1]))


plt.subplot(4,2,5)
plt.title('Trumpet')
plt.plot(tt_array,signalt)
plt.xlabel('time (sec)')
plt.ylabel('amplitude')

plt.subplot(4,2,6)
plt.plot(tfrequency[:Nt//2+1],np.abs(YT[:Nt//2+1]))


plt.subplot(4,2,7)
plt.title('Flute')
plt.plot(tf_array,signalf)
plt.xlabel('time (sec)')
plt.ylabel('amplitude')

plt.subplot(4,2,8)
plt.plot(ffrequency[:Nf//2+1],np.abs(YF[:Nf//2+1]))
```

this then proceeds to plot:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/3d67a81c-5c84-4cbc-8780-fb02b3d2ae7c)

which you can see that this plot is almost perfect to the demonstration plot given from the cell above. 

# Adding Noise

In this task, we are adding noise to a .wav file by first downloading, creating, or selecting an existing .wav file. We then read in the chosen file and perform a Fast Fourier Transform (FFT) to analyze its frequency components. Next, we introduce noise by altering one of the Fourier coefficients to a non-zero value. Afterward, we apply the inverse Fourier transform (IFFT) to create a new sound file with the added noise. Finally, we play the resulting file with the introduced noise using the provided code snippet `Audio(data=newsignal, rate=samplerate)`. This process allows us to examine the impact of noise on the audio content.

```python
sampleratev2,signalv2 = wavfile.read('violinC4.wav')
new = fft(signalv2)

nnoise = 15000
randoms = np.random.randint(low=0,high=len(new),size=nnoise)
ampmax = 20000
amps = -ampmax +np.random.random(size=nnoise)*2*ampmax
Ynoise = new.copy()
Ynoise[randoms] = amps
newnoise = ifft(Ynoise)

Audio(data=newnoise, rate=sampleratev)

samplerate, signal = wavfile.read('violinC4.wav')
Audio(data=signal,rate=samplerate)
```

which then produces the same note from the different instruments with added noise. 


