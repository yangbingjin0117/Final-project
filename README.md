# Decoding Biological 0s and 1s: Simulating the Collins Genetic Toggle Switch

## About Me
I am a freshman learning how Python and mathematical modeling can be used to explore biological systems and dynamical behaviors.

## My Question
How do two mutually repressing proteins form a bistable genetic switch with cellular memory?

## My Dataset
This **simulated dataset** (`data/toggle_switch_data.csv`) is generated using Euler's method from the Collins genetic toggle switch differential equations (*Modeling Life*, Chapter 3.5). It contains time steps and protein concentrations (`R` and `C`) under two different initial conditions.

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
