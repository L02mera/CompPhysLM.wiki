Welcome to the CompPhysLM wiki!


```python
def lucky7(test_value):
  ''' check if the input number is equal to 7(and between 1 and 10) '''
  if test_value > 10:
    print("This number is not between the barriers (too high)")
    return 99
  elif test_value < 1:
    print("This number is not between the barriers (too low)")
    return -99
  elif test_value == 7:
    print("Lucky Guess!")
    return 1
  else:
    print("not correct - better luck next time!") 
    return 0
```