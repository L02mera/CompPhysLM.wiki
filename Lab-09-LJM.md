# Goal

In this lab we had a look into earth quake graphs and what they really mean with taking in data and visualizing the data with given data.

# Summary

First off, The 1985 earthquake in Mexico City had devastating effects, particularly on buildings with heights between 6-15 stories, many of which collapsed due to the seismic waves. Despite the epicenter being nearly 300 km away, the soil conditions near Mexico City amplified the seismic waves, exacerbating the damage. In this lab, seismic data from the earthquake is analyzed using Fourier transform to identify dominant frequencies in the surface waves. By comparing these frequencies to the natural frequencies of buildings, it becomes apparent why structures in the 6-15 story range were so severely impacted. Recommendations for changes in the building code should focus on improving the structural resilience of buildings within this height range, potentially through reinforcement techniques or stricter construction regulations, to mitigate future damage from similar seismic events. 

# Fourier Transform

In the context of Fourier analysis, discrete Fourier transforms (DFTs) are used to analyze time-domain data, such as amplitude of displacement or intensity versus time, denoted as $y(t)$. Key parameters include the number of points N in the time-domain data and the time step $\Delta t$, which determines the maximum frequency $f_{\text{max}}$ that can be contained in the data  $f_{\text{max}} = 1/\Delta t$. The Nyquist frequency $f_{\text{Nyquist}}$, representing the maximum measurable frequency, is half of $f_{\text{max}}$. The frequency step $\Delta f$ signifies the smallest frequency present in $y(t)$, computed as $\Delta f$ = $f_{\text{max}}$/N. To generate the Fourier spectrum from the time-domain data, the Fourier transform is applied using the `fft` function from `np.fft` module, yielding a complex vector of length N. Taking the absolute value of this result provides the amplitude of the Fourier spectrum. Typically, the spectrum is plotted over a frequency range from $\Delta f$ to $f_{\text{Nyquist}}$, with frequencies computed using `np.arange(1,N+1)*\Delta f`. To scale the amplitudes appropriately, some practitioners divide the Fourier amplitudes by the number of data points, N. This normalization ensures that the values remain manageable for visualization and analysis purposes.

## Imports

```python
# import numpy, pyplot
import numpy as np
from matplotlib import pyplot as plt
```

# Earthquakes From 1984-1986

To analyze earthquake data from 1984 through 1986, the provided data file, accessible at the given URL, is downloaded into the Google Drive folder using the `wget` command. Subsequently, the data file is read using the `Table.read()` function from the `astropy.table` module, assigning the loaded data to the variable `equakes`. By printing out the table, the columns and their respective information are displayed, facilitating further examination and analysis of the earthquake data.

My code:
```python
# your code here to pull file with wget
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/earthquakes-1984-1986.csv

# your code to read in the file
from astropy.table import Table
equakes = Table.read('earthquakes-1984-1986.csv')
```

# Visualizing

To visualize the spatial distribution of earthquakes from 1984 through 1986, a scatter plot is generated using `plt.scatter`, with latitude plotted against longitude. The size of each point on the plot is scaled according to the magnitude of the corresponding earthquake. This approach enables a graphical representation of the geographic locations of earthquakes, with larger points indicating earthquakes of greater magnitude.

**QUESTION FROM LAB**

What can you conclude about the positions of the earthquakes on the surface of the Earth?  Are the earthquakes distributed evenly across the surface?  Explain.

not really there are more blue points on the edges of countries and you can see that they are more common on the eastern side of the globe where japan is. 

My Code:

```python
# your code here
Elat = equakes['latitude']
Elong = equakes['longitude']
Emag = equakes['mag'] 
plt.scatter(Elong,Elat,s=Emag)
plt.xlabel('longitude')
plt.ylabel('latitude')
```

this then plot's:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/837aaffa-a730-4968-bf14-7e35aecc9a11)

which showcases the world wide map of earthquakes. 

# Magnitudes

To analyze the distribution of earthquake magnitudes from 1984 through 1986, a histogram is created using `plt.hist`. An array named `mybins` is generated to define the bins for the histogram, ranging from 2 to 8.5 with steps of 0.5. By specifying `bins=mybins` as an optional argument in `plt.hist`, the histogram is plotted using the predefined bins. Additionally, the y-axis scale is set to logarithmic using `plt.yscale('log')` to better visualize the distribution, particularly for smaller magnitude earthquakes.

**QUESTION FROM LAB**

The Mexico City earthquake had a magnitude of 8.  How common are earthquakes of this intensity?

very uncommon like 0.01% of a 8

To answer this quantitatively, calculate the fraction of all earthquakes with $mag > 2.5$ that have a magnitude equal to 8.

```python
# plot histogram of magnitudes
mybins = np.arange(2,9.5,0.5)
plt.hist(Emag,bins=mybins)
plt.yscale('log')


#Question
Totalemag = 0 
Totalemag8 = 0 

for i in range(0,len(Emag)):
  if Emag[i] > 2.5 :
    Totalemag += 1
  continue
for i in range(0,len(Emag)):
  if Emag[i] == 8.0 :
    Totalemag8 += 1
  continue
Frac = Totalemag8/Totalemag
print(f"The fraction is {Frac}")
```

This then plots:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/622dc586-38d3-4b7a-931a-d6b315f03f15)

During the two-year period, a total of 19,685 earthquakes were recorded, with most falling between magnitudes 4 and 5. The earthquake in Mexico City was exceptionally strong at magnitude 8. Out of all earthquakes during this time, it was notably rare.

# Seismic Waves

The seismic waveform data for the 1985 Mexico City earthquake is provided in a CSV file accessible at the URL:

https://facultyweb.siena.edu/~rfinn/teaching/phys250/mex1985_waveform.csv

The dataset consists of five columns: measurement number (n), time of measurement, acceleration, velocity, and displacement. To analyze the data in Python, one can utilize the `Table` class from the `astropy.table` module to read the CSV file and organize the seismic waveform information for further processing and examination.

To do this i used wget and .read:

```python
# your code to grab the file using wget
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/mex1985_waveform.csv

# your code to read in the file use Table.read
Mexquakes = Table.read('mex1985_waveform.csv')
# print the table so you can see the names of the columns
print(Mexquakes)
```
the data table then looked like this:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/5355b677-2bda-47a9-af14-4bfaa4fd858a)

To visualize the seismic waveform data, three plots are created with acceleration, velocity, and displacement plotted against time. Each plot is arranged in a grid with three rows and one column. The acceleration is measured in cm/s^2, the velocity in cm/s, and the displacement in cm. By plotting these parameters against time, the evolution of the seismic waves over the recording period can be observed and analyzed.

**QUESTION FROM LAB**

Can you notice any oscillations in the time series data?  If so, what is the approximate period of the oscillations?

Yes below you can see oscillation but very quick and shirt in length. 

```python
# plot the amplitude of acceleration, velocity, and displacement versus time
Time = Mexquakes['time']
Accel = Mexquakes['accel']
Vel = Mexquakes['vel']
Displ = Mexquakes['displ']

plt.figure(figsize=(15,10))
plt.subplot(3,1,1)
plt.plot(Time,Accel,'r',label='Acceleration Amplitude')
plt.xlabel('Time')
plt.ylabel('Amplitude')
plt.legend()


plt.subplot(3,1,2)
plt.plot(Time,Vel,'b',label='Velocity Amplitude')
plt.xlabel('Time')
plt.ylabel('Amplitude')
plt.legend()


plt.subplot(3,1,3)
plt.plot(Time,Displ,'k',label='Displacement Amplitude')
plt.xlabel('Time')
plt.ylabel('Amplitude')
plt.legend()
```

this then plots:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/d04ea47d-490c-4cc9-95cf-53a5f321e3a6)

To gain a clearer understanding of the seismic waves recorded, we can construct a frequency spectrum by taking the Fourier transform of the acceleration, velocity, and displacement data. This process involves analyzing the frequency components present in the waveform data, which can help identify the different types of waves involved and their respective frequencies. By examining the frequency spectrum, we can discern the dominant frequencies and better understand the nature of the seismic event, including any underlying wave phenomena contributing to the oscillations observed in the data plots.

# Frequency Spectrum 

To analyze the frequency content of the seismic waveform data, Fourier spectra of the acceleration, velocity, and displacement are plotted using the `fft` function from the `np.fft` module in Python. The plots are arranged in a grid with three rows and one column using the `subplot` command. Two versions of each spectrum are generated: one where the frequency axis extends to the Nyquist frequency (`frequency[0:N//2+1]`), providing a comprehensive view of the frequency range, and another where the plot focuses on the dominant frequencies. This focus is achieved by setting limits on the x-axis using `plt.xlim(xmin, xmax)`. These spectra offer insights into the predominant frequencies present in the seismic waveforms, aiding in the identification of key wave characteristics and phenomena contributing to the recorded oscillations.

**QUESTIONS FROM LAB**
1. At what frequency is the amplitude maximum?  Over what range in frequencies does the Fourier spectrum show large amplitudes?
1. Are the frequencies the same for the acceleration, velocity, and displacement data?
2. Convert the range of dominant frequencies of the acceleration into a corresponding range in periods, where $f = 1/T$.

```python
# your code to calculate fft here
from numpy.fft import fft,rfft
Faccel = rfft(Accel)
Fvel = rfft(Vel)
Fdispl = rfft(Displ)

# your code to plot the results here for frequencies up to the Nyquist frequency
plt.figure(figsize=(15,10))

plt.subplot(3,1,1)
plt.plot(np.abs(Faccel[0:len(Time)//2+1]),'r',label='Fourier Accleration')
plt.ylabel('Fourier Spectrum')
plt.legend()

plt.subplot(3,1,2)
plt.plot(np.abs(Fvel[0:len(Time)//2+1]),'b',label='Fourier Velcity')
plt.ylabel('Fourier Spectrum')
plt.legend()

plt.subplot(3,1,3)
plt.plot(np.abs(Fdispl[0:len(Time)//2+1]),'k',label='Fourier Displacement')
plt.ylabel('Fourier Spectrum')
plt.legend()
```

this then plots:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/56a101c3-e2d7-4547-a599-814e5b9e8c9e)

with this plot we can then move on to the next part of what to plot with cobinationa dn full description

```python
# your code to plot the results here for the frequency range where the amplitudes are large
plt.figure(figsize=(15,10))
plt.subplot(3,2,1)
plt.plot(np.abs(Faccel),'r',label='Fourier Accleration')
plt.ylabel('Fourier Spectrum')
plt.legend()

plt.subplot(3,2,3)
plt.plot(np.abs(Fvel),'b',label='Fourier Velcity')
plt.ylabel('Fourier Spectrum')
plt.legend()

plt.subplot(3,2,5)
plt.plot(np.abs(Fdispl),'k',label='Fourier Displacement')
plt.ylabel('Fourier Spectrum')
plt.legend()

################################################################################

plt.subplot(3,2,2)
plt.plot(np.abs(Faccel),'r',label='Fourier Accleration Limited')
plt.ylabel('Fourier Spectrum')
plt.xlim(min(Time),max(Time))
plt.legend()

plt.subplot(3,2,4)
plt.plot(np.abs(Fvel),'b',label='Fourier Velcity Limited')
plt.ylabel('Fourier Spectrum')
plt.xlim(min(Time),max(Time))
plt.legend()

plt.subplot(3,2,6)
plt.plot(np.abs(Fdispl),'k',label='Fourier Displacement Limited')
plt.ylabel('Fourier Spectrum')
plt.xlim(min(Time),max(Time))
plt.legend()
```

this then plots:

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/a82b5c67-e75f-4890-9b50-9b3bddade5dd)

The Fourier spectra plotted on the left show the real frequencies in their full range, providing a comprehensive view of the data. However, this can make it difficult to discern key features. On the right, the spectra are focused on the frequency range from 0 to 2 hertz, allowing for a clearer understanding of the dominant frequencies present in the seismic waves. The strongest waves are observed to range from approximately 0.25 hertz to 0.6 hertz, with peak amplitudes for acceleration, velocity, and displacement occurring around the 0.5 hertz mark. By identifying acceleration amplitudes greater than 10,000, the period corresponding to the highest values is determined. This is achieved by dividing 1 by the maximum and minimum frequencies, resulting in a range of times between 1.51 seconds and 3.16 seconds during which the peaks occurred. This analysis provides valuable insights into the timing and characteristics of the seismic event.

# Recommending Changes in Construction Practices

As a structural engineer, it's crucial to consider the resonance frequencies of buildings to avoid potential structural vulnerabilities during earthquakes. The scaling relation between resonant frequency or period and the number of stories in a building is expressed by the equations: $f_0 = \frac{10}{N_{stories}}$ for frequency, and $T_0 = 0.1 \times N_{stories}$ for period, where $N_{stories}$ represents the number of stories in the building. This relationship indicates that as the number of stories increases, the resonant frequency decreases, and vice versa. By understanding and applying these scaling relations, engineers can design buildings with resonant frequencies that are sufficiently different from the frequencies associated with earthquake waves, thereby minimizing the risk of resonance-induced structural damage during seismic events.

**QUESTIONS FROM LAB**

1. Based on this, what size buildings would resonate if another similar earthquake struck near Mexico City?  

Buildings with fewer stories would resonate more strongly with earthquake waves. For example, a 10-story building would resonate at a frequency of 1 Hz, while a 5-story building would resonate at 2 Hz. Hence, smaller buildings, such as those with fewer stories, are more prone to resonance.

1. What changes, if any, would you recommend to the building code regarding the construction of new multistory buildings? Justify your response.

I would recommend revising the building code to mandate stricter regulations for taller structures, such as requiring more robust structural designs and materials to mitigate resonance risks. Additionally, implementing damping systems or frequency-tuning techniques could help reduce resonance effects in multistory buildings, enhancing overall structural resilience and safety against seismic events.

