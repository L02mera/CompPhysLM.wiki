# Goal Of The Lab 

the purpose of this lab was to mainly refresh our minds on python code in colab

# Summary

For the first couple of cells in the colab we were asked to fix code from simple expressions. We then got a refresh on a text cell on how to make bold, italic, and expressions in the cell. the next section consisted of basic formatting of strings and a refresh on lists with index's. Then the section after that was about loops (while, for) and how to use them with basic loop problems. Conditionals was the next section about "if" and doing problem to learn the basics of the If statements. We then got into function and made a couple of function showcasing basic function things. After that we then got into doing some physics problem, first on a white board we found the functions for acceleration, velocity, and position to plot on 3 different plots. Finally we did the final section with plotting the sin and cosine functions.

## Functions 
```python
# Your code here
def feet2miles(FEET):
  miles = FEET/5280
  return miles


# This part is for testing the above.

m = feet2miles(5280)
print(m) # Should be 1

m = feet2miles(1)
print(m)

m = feet2miles(1000)
print(m)
```
## Conditionals
Below is the code i used for the last problem in the conditional section 
```python
#Are these two strings equal? If not write some code to figure out what is different.
x = "00000000000000000000000000000000000000000000000000"
y = "00000000000000000000000000000000000000000000O00000"

if x == y:
  print("x and y are the same")
else:
  if len(x) == len(y):
    for i in range(len(x)):
      if x[i] == y[i]:
        continue
      else:
        print(f"there is a difference at character number: {i}")
```

## Loops

```python
fib = [1,2,3,5,8,13,21,34,55,84]

# Loop over this list and print out the entries 2 ways:
# * Just iterating over each entry in the list
i = 0
while i < 10:
  print(fib[i])
  i = i+1
# * Using "range" and referencing the entries by index
for x in range(0,10):
  print(fib[x])
```

# Graphs And Figures

## Below is the plot i made from the following physics problem using kinematic equation. you can see the function for each plot in the plot:

Suppose you are standing on a cliff 50 meters high. You throw a ball almost straight up with a velocity of 15 m/s. It misses the edge of the cliff on the way down so it will continue all the way to the ground below.
Neglecting air resistance, solve for the height, velocity, and acceleration of the ball as a function of time. Write your solution on a whiteboard and check your results with your instructor.
Once you have your solution approved, write the functions that you determined here. Be sure to use the latex/markup features to display the equations in a nice format.

![download](https://github.com/L02mera/CompPhysLM/assets/135058438/cd87b91c-9a88-4029-b4a8-2140f9587565)

This plot is important to learn because this is somewhat of the base of the future lesson we will learn. I'm sure later in the course we will do more problems with something moving or in free fall, so knowing how to plot the different function related to a object moving is very important.

## Below is the colab coded sine and cosine function:
![image](https://github.com/L02mera/CompPhysLM/assets/135058438/29f18c54-b9d6-43e0-aa41-b010702d34e2)

this plot is important because it is the start for the unit circle lesson and learning how sin and cosine works to the unit circle, so this can be use on future lessons. 
