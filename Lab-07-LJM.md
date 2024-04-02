# Goal

The goal for this lab was to write code to implement the trapezoid method of integration and then use this function to calculate the integral in several different physical situations.

# Summary

During this lab we first started off with writing a function to implement "The Trapezoid Integration Method". After implementing the Trapezoid Integration Method function, we applied it to calculate the area under a half circle. Utilizing the defined function for the circle and the trapezoid integration method, we accurately estimated the area under the curve. By varying the number of steps in the x-direction, we observed how the accuracy of the integral improved as the step size decreased. Subsequently, we extended our analysis to integrate the Gaussian distribution function within different standard deviation ranges. Comparisons with expected values allowed us to assess the accuracy of our integration method. Additionally, we explored using Python's built-in functions for integration, leveraging `scipy.integrate.trapezoid` to verify our results. Finally, we introduced the Monte Carlo integration method, enhancing it with visualization capabilities to provide a deeper understanding of the integration process. This comprehensive approach enabled us to successfully take one the numerical integration tasks across various mathematical functions. 


# Trapezoid Integration Method

The function **trap** integrates a given function \( f(x) \) using the trapezoid method. It takes as input arrays of \( y \) values and \( x \) values spanning from $x_{\text{min}}$ to $x_{\text{max}}$. The function calculates the integral of \( f(x) \) over the specified range and returns the result.

The function for this is below:
```python
# write your function here
def trap(y,x):
  Area_Trap = 0
  for i in range(1,len(x)):
    Area_Trap += 1/2 * (y[i-1] + y[i]) * (x[i]-x[i-1])
  return Area_Trap
```

# Area Under The Half Circle

The given equations describe the properties of a circle with radius \( r = 2 \) centered at the origin. The general equation $r^2 = x^2 + y^2$ represents the relationship between the radius \( r \) and the \( x \) and \( y \) coordinates of points on the circle. Solving for the \( y \) coordinate in terms of \( x \), the equation $f(x) = y = \sqrt{2^2 - x^2}$ provides the \( y \) coordinate of points on the circle given their \( x \) coordinate. This equation helps in defining the circular shape and facilitates calculations related to points on the circle's circumference.

The function for this is below:
```python
# write your function mycircle here
def mycircle(x,r=2):
  y = np.sqrt((r**2)-(x**2))
  return y
```

## Calculate the area under the half circle using integration

In the subsequent code cell, an array of \( x \) values ranging from \(-2\) to \(2\) with \(100\) divisions will be generated. These \( x \) values will be used as input to compute corresponding \( y \) values using the **mycircle** function. Subsequently, the **trap** function will be utilized to calculate the area under the circle defined by the generated \( x \) and \( y \) values. Finally, the resulting area value will be printed using a formatted print statement, rounded to five decimal places. This process allows for the numerical estimation of the area enclosed by the circle and facilitates its accurate representation.

The code i wrote for this is below:
```python
XVals = np.linspace(-2,2,100)
YVals = mycircle(XVals)
AreaT = trap(YVals,XVals)

print(f"the area of the circle is: {AreaT:.5f}")
```

## Determine the Accuracy of Your Integral

* Comparing my answer with the accepted value of the integral.

* I also found the percent error
The code i wrote for this is below:
```python
PercentERROR = ((6.28319-6.27644)/(6.28319)) * 100
print(PercentERROR)
```
Output:

```python
0.10742950634948578
```

## Spacing in the x array

* **SUMMARY**: describe how the accuracy of your integral changes as the size of the steps in the x direction decreases?

As the size of steps in the x-direction decreases in numerical integration methods like the trapezoidal or Simpson's rules, accuracy typically improves. Smaller step sizes mean more points are sampled across the function, leading to a finer approximation of the curve and reduced error. However, this improvement comes at the cost of increased computational complexity due to the need for more evaluations. Despite this, finer step sizes bring the numerical approximation closer to the true value of the integral.

The code i wrote for this is below:
```python
XVals = np.linspace(-2,2,1000)
YVals = mycircle(XVals)
AreaT = trap(YVals,XVals)

print(f"the area of the circle is: {AreaT:.5f}")

PercentERROR = (np.abs(6.28319-6.28297)/(6.28319)) * 100
print(PercentERROR)
````

Output:

```python
the area of the circle is: 6.28297
0.003501406132880799
```

#Integral of the Gaussian Distribution

The gaussian function (aka normal distribution) is:
$$  f(x) = \frac{1}{\sqrt{2 \pi} \sigma} e^{-\frac{1}{2}\left(\frac{x-\bar{x}}{\sigma}\right)^2} $$

where:
* $\bar{x}$ is the average of a distribution
* $\sigma$ is the standard deviation of the distribution


The function **mygauss** takes three input parameters: \( x \), \( mean \), and \( sigma \). It computes the value of the Gaussian function \( f(x) \) for the given \( x \), mean, and standard deviation \( sigma \). The function then returns the computed value of \( f(x) \).

The function for this is below:
```python
def mygauss(x,mean=0,sigma=1):
  Func = (1/np.sqrt(2*np.pi)*sigma) * (np.e**((-1/2)*((x-mean)/sigma)**2))
  return Func
```

## Integrate your gaussian

The code aims to integrate the Gaussian function within the range from \( -sigma \) to \( sigma \). After computing the integral, it compares the obtained result with the expected answer derived from the properties of the normal distribution. The expected answer is obtained from established mathematical formulations for the Gaussian function, typically provided in statistical references or textbooks. The percent error between the calculated and expected values is then computed to assess the accuracy of the numerical integration. This process enables validation of the integration method and provides insights into the precision of the computed result relative to theoretical expectations.
The code i wrote for this is below:

```python
x = np.linspace(-1,1,100)
y = mygauss(x,0,1)
A = trap(y,x)
print(A)

PercentE = ((np.abs(.682-A))/.682) * 100
print(PercentE)
```

Output:

```python
0.6826730329991482
0.09868519049092601
```

### Calculate the integral for:
* $ -2\sigma \le x \le 2\sigma $

and comparing with the accepted answer.

The code i wrote for this is below:
```python
x = np.linspace(-2,2,100)
y = mygauss(x,0,1)
A = trap(y,x)
print(A)

PercentE = ((np.abs(.954-A))/.954) * 100
print(PercentE)
```

Output:

```python
0.9544703570623156
0.049303675295145184
```

### Calculate the integral for:
* $ -3\sigma \le x \le 3\sigma $

and comparing with the accepted answer.

The code i wrote for this is below:
```python
x = np.linspace(-3,3,100)
y = mygauss(x,0,1)
A = trap(y,x)
print(A)

PercentE = ((np.abs(.996-A))/.996) * 100
print(PercentE)
```

Output:

```python
0.9972920676269245
0.12972566535386193
```

# Python Built-In Functions

* For this part we are going to use python's built-in functions to complete the integration.

* i will be using the ```scipy.integrate.trapezoid``` function to perform the integration.

The code i wrote for this is below:
```python
# import scipy.integrate.trapezoid
from scipy.integrate import trapezoid as TrapM
# set up x and y arrays for the half circle
xArray = np.linspace(-2,2,1000000)
yArray = mycircle(xArray)
# call scipy.integrate.trapezoid to perform the integration
IntegralT = TrapM(yArray,xArray)
# print your result and the expected answer in a formatted print statement
print(f"The Area of a half circle is: {IntegralT:.5f}")
```

Output:
```python
The Area of a half circle is: 6.28319
```

The second part i wrote is below:
```python
# import scipy.integrate.trapezoid
from scipy.integrate import trapezoid as TrapM
# set up x and y arrays for the gaussian
xArray = np.linspace(-1,1,1000000)
yArray = mygauss(xArray)
# call scipy.integrate.trapezoid to perform the integration between $-1\sigma \le x \le 1\sigma$.
IntegralT = TrapM(yArray,xArray)
# print your result and the expected answer in a formatted print statement
print(f"The Area Of the Gaussian function is: {IntegralT:.5f}")
```

Output:

```python
The Area Of the Gaussian function is: 0.68269
```

# Monte Carlo

The function **mcintegrate** will have an optional input argument named **visualize**, which defaults to ```False```. If **visualize** is set to ```True```, the function will create a plot that includes the following elements: the function being integrated represented by a black solid line, points falling below the function depicted as blue circles, points above the function shown as red circles, and a title reporting the area under the curve. This visualization provides a graphical representation of the Monte Carlo integration process, aiding in understanding the distribution of points relative to the function and facilitating interpretation of the integration result.

```python
# your monte carlo function here
def mcintegrate(visualize=False):
  xrandom = np.random.uniform(low=-2,high=2,size=10000)
  yrandom = np.random.uniform(low=0,high=2,size=10000)
  XVals = np.linspace(-2,2,10000)
  YVals = mycircle(XVals)
  if visualize == True:
    bluex = []
    bluey = []
    redx = []
    redy = []
    for i in range (0,len(xrandom)):
      ytest = mycircle(xrandom[i])
      if yrandom[i] < ytest:
        bluex.append(xrandom[i])
        bluey.append(yrandom[i])
      elif yrandom[i] > ytest:
        redx.append(xrandom[i])
        redy.append(yrandom[i])

    Ngood = np.sum(len(bluex))+ np.sum(len(bluey))
    Nbad =  np.sum(len(redx)) + np.sum(len(redy))
    Area = ((Ngood)/(Ngood+Nbad)) * 8
    plt.plot(redx,redy,'ro',label='bad')
    plt.plot(bluex,bluey,'bo',label='good')
    plt.plot(XVals,YVals,'k',linewidth=4,label='Function')
    plt.title(f'Monte Carlo Function Plot with the Area as: {Area}')
    plt.xlabel('X values')
    plt.ylabel('Y values')
    plt.legend()
    return Area
```

## Running My Monte Carlo Integration Function

* Useing my function for integrating the area under the curve in the first part of the lab.
* I will set ```visualize=True``` to see make sure your function is behaving as expected.

```python
# your code to calculate the area of a half circle using monte carlo
mcintegrate(visualize=True)
```

This code then outputs a plot that has a different area every time from the randomness

![image](https://github.com/L02mera/CompPhysLM/assets/135058438/44de0f22-c009-4fdb-a22f-41f2d96d22b4)




