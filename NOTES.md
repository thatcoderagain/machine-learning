

### Steps in any Machine Learning Project

- Gather Data
- Generate hypothesis class
- Define loss function
- Validate results
- Run algorithm
- Find algorithm


### Learning algo

- finding values of hyperparameters
- Process of data cleaning

### Cross validation

It's a way to evaluate a learning algorithm


| Parameter                      | Hyperparameter                      |
|--------------------------------|-------------------------------------|
| Change as ML algorithm changes | Don't change as ML algorithm chages |
| Eg: $θ_0$, $θ_1$, $θ_2$        | Eg: k, d                            |



| Testing error                                                      | Cross validation error                                                                                                                                                         |
|--------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Best way to find the hypothesis or evaluate classifier performance | Perform to evaluate the performance of learning algorithms, where we make multiple sets of trainig-test data from training data itself and compare results to reduce the error |



### Sign function
> `Sign` ($θ_1$ $x_1$ + $θ_2$ $x_2$ + $θ_0$)
> 
> `+1` if ($θ_1$ $x_1$ + $θ_2$ $x_2$ + $θ_0$) > 0
> 
> `-1` if ($θ_1$ $x_1$ + $θ_2$ $x_2$ + $θ_0$) < 0

#### Equation of line 
 
> y = m.x + c
 
> m = - $θ_1$ / $θ_2$
 
> c = - $θ_0$ / $θ_1$
 
> $ \therefore $ $ \space $ y = (- $θ_1$ / $θ_2$) . x + (- $θ_0$ / $θ_1$)
