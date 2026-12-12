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
```
This reads the exported CSV file and stores the simulation table in a pandas DataFrame called `df`.

### 2. Update protein concentrations using Euler's method
```python
dR = (k / (1 + C[i]**4)) - R[i]
R[i+1] = R[i] + dR * dt
```
This calculates the rate of change `dR` from mutual repression and updates the concentration of protein `R` at the next time step.

### 3. Plot the time series trajectory
```python
plt.plot(df['Time'], df['Case1_R_high_init'], label='Protein R (Init=3.0)')
```
This plots time on the x-axis and the concentration of protein `R` on the y-axis to show how it stabilizes over time.

## How I Used GenAI
I asked GenAI to help translate the Collins toggle switch differential equations into Euler's method in Python and design clear phase portrait visualizations. I then checked the equations against the textbook and made sure I could explain every line of code.

## What I Learned
I learned how to simulate nonlinear differential equations with Euler's method, export data to CSV, visualize time series and vector fields in Matplotlib, organize a GitHub repository, and explain Python code in my own words.

## Notebook
[Open the Jupyter notebook](notebook/toggle_switch_project.ipynb)

## My Colab Notebook

The submitted notebook is available here:

[Open My Jupyter Notebook](https://drive.google.com/drive/folders/11Vvmu6e2KWaU7CxnHchHrER0AI7_TQW1?usp=drive_link)

> Make sure the Google Drive sharing setting is **Anyone with the link → Viewer** so the notebook can be opened by your instructor.

## Project Demonstration Video
The submitted student repository also contains an MP4 laptop screen recording demonstrating the project. In the video, I briefly show the GitHub README, open and run the notebook, explain the two figures, and explain the Euler's method code block.

File location: `video/project_demo.mp4`
