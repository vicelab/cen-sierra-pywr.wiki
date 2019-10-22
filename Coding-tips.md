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
if timestep.index == 0:
    self.water_year_type = 3
```

### Alternatives for reading in a csv
As an extension to the above, there are several ways to read in a csv file for use in a function.
1. `mydata = pd.read_csv("mydata.csv")` - DO NOT do this every time step. Once during the run is fine, as follows.
2. An alternative to the above could be:
```python
if timestep.step == 0:
    self.mydata = pd.read_csv("mydata.csv")
Q = self.mydata[timestep.datetime] # or however you need to lookup data
```
3. Use `self.read_csv`.
```python
mydata = pd.read_csv("mydata.csv")
```
You can safely do this every time step. It won't be super speedy, but it is reasonably fast and automates caching data (i.e., #2 above).

4. Use a custom `def setup()` function within the parameter class:
```python
def setup(self):
    super(MyParameter).setup()
    mydata = pd.read_csv("mydata.csv")  # or mydata = self.read_csv("mydata.csv")
```
Now, `mydata` is available in the main value/_value function as `self.mydata`.

5. Use Pywr's built-in `dataframe` parameter type:
```json
    "node/STN_25 Headflow/Runoff": {
      "type": "dataframe",
      "url": "../data/Stanislaus River/Scenarios/Livneh/runoff/tot_runoff_sb25.csv",
      "column": "flw",
      "index_col": "Date",
      "parse_dates": true
    },
```
With this approach, this data can now be accessed via a Python function as:
```python
Q = self.model.parameters['node/STN_25 Headflow/Runoff'].value(timestep, scenario_index)
```
or
```python
Q_series = self.model.parameters['node/STN_25 Headflow/Runoff'].dataframe
```
With the latter approach, the entire timeseries is available as a Pandas Series indexed by date for, say, looking forward or backward. Thus, the following is equivalent to the first `Q = ...value(timestep, scenario_index)` approach:
```python
self.model.parameters['node/STN_25 Headflow/Runoff'].dataframe[timestep.datetime]
```