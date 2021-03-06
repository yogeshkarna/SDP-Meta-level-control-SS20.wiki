```

    #Instantiating the MetaLevelControl class
    MLC = MetaLevelControl()
    MLC.setMultipliers(intrinsic_value_multiplier, time_cost_multiplier)
    MLC.setStepInfo(time_duration, num_of_steps)

    model = lambda x, a, b, c: a * np.arctan(x + b) + c

    #Simulating online anytime kmeans where each time step will have solution qualities from 0 to t time.  
    for i in range(time_duration):
        qualities_in_each_time_frame = qualities[0:i]

        #Myopic stopping condition
        myopic_stopping_point, utility, condition = MLC.fit(qualities_in_each_time_frame, model)
        print(condition)
        if condition == True:
            print(myopic_stopping_point, utility)
            break
```

## Steps breakdown

### 1. Initialize the class
```
MLC = MetaLevelControl()
```

### 2. Using the setters functions, initialize the configuration variables of the meta-level control
```
MLC.setMultipliers(intrinsic_value_multiplier, time_cost_multiplier)
MLC.setStepInfo(time_duration, num_of_steps)
```

### 3. A model for projecting the performance of the solutions. Use appropriate models according to your preference.
```
model = lambda x, a, b, c: a * np.arctan(x + b) + c
```

### 4. Simulating "online" anytime algorithm by using t solutions produced by the algorithm in t time steps.
```
for i in range(time_duration):
        qualities_in_each_time_frame = qualities[0:i]
```

### 5. Call the fit() of MLC class with model-to-fit and qualities till t time step. The function returns the myopic stopping point, utility function and flag (if the optimal stopping point is found or not)
```
myopic_stopping_point, utility, condition = MLC.fit(qualities_in_each_time_frame, model)
```

### 6. If flag is True (if the optimal stopping point has been found), break the anytime algorithm and use the solution in the stopping point.
```
if condition == True:
       print(myopic_stopping_point, utility)
       break
```