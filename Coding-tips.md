Welcome to the sierra-pywr wiki! Here are some tips for coding:

### Add a variable that is stored between timesteps
The class-based approach of Pywr allows us to add an attribute to each class. If you have access to the full class (parameter), then you can define the initial value of the class attribute (variable) in the beginning like:

```python
MyIFRParameter(Parameter):
    water_year_type = 3
    def value(timestep, scenario_index):
        # update the water year type on the first day of each month, starting in Feb.
        if 2 <= timestep.month <= 9 and timestep.day == 1:
            self.water_year_type = ... # add logic here
        
        # now, we can use water year type
        if self.water_year_type == X:
            IFR = ... # add logic here
        return IFR
```

If you don't have access to the class, and just the function content, then you could write, say:
```
if timestep.step == 0:
    self.water_year_type = 3
```