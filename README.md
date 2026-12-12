# Simulating the Collins Bistable Genetic Toggle Switch via Python

## About Me
I am a freshman learning how Python and mathematical modeling can be used to explore biological systems and dynamical behaviors.

## My Question
How do two mutually repressing proteins form a bistable genetic switch with cellular memory through nonlinear negative feedback loops?
## My Dataset
教科書Garfinkel, A., Shevtsov, J., & Guo, Y. (2017). Modeling Life: The Mathematics of Biological Systems. Springer. (Chapter 3.5: Basins of Attraction – The Collins Genetic Toggle Switch, pp. 154–155)

## Python Tools
- Python
- NumPy
- pandas
- Matplotlib

## Results
### Figure 1. Bistable time series under different initial conditions
![Time series plot](images/figure1_timeseries.png)

When protein `R` starts higher than `C`, the system settles into a high-`R` / low-`C` equilibrium; when `C` starts higher than `R`, it switches to a low-`R` / high-`C` equilibrium, demonstrating binary memory.

### Figure 2. Phase portrait and nullclines of the toggle switch
![Phase portrait](images/figure2_phase_portrait.png)

The vector field and nullcline intersections reveal two stable equilibrium points (ON/OFF states) separated by an unstable saddle point in the middle.

## Code I Can Explain
### 1. Read the simulated CSV file
```python
df = pd.read_csv('toggle_switch_data.csv')
