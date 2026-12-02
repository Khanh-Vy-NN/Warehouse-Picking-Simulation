# Warehouse Picking Simulation

This project uses discrete-event simulation to examine order waiting time and picker utilization in a warehouse queue. It models one picker serving 24 orders during a 480-minute shift and repeats the simulation 1,000 times to capture variability in arrivals and picking durations.

## Model Assumptions

- The first order arrives at time 0.
- Each subsequent interarrival time is sampled uniformly from 15 to 25 minutes.
- Each picking time is sampled from a normal distribution with a mean of 20 minutes and a standard deviation of 6 minutes.
- One picker processes orders in first-in, first-out (FIFO) order.
- The shift length is 480 minutes.
- The simulation runs 1,000 replications.

## Simulation Logic

For each order, the model records its arrival, service start, service duration, completion, waiting time, and the picker's idle time. The next order starts immediately when the picker is free. Otherwise, it waits until the previous order is complete.

$$
\text{Waiting Time}_i = \text{Start Time}_i - \text{Arrival Time}_i
$$

The notebook summarizes average waiting time per order, total picker idle time, and the final order's completion time relative to the shift length across simulation replications.

## Recorded Example Output

| Metric | Mean across 1,000 runs | Standard deviation |
|---|---:|---:|
| Average waiting time per order | 14.01 minutes | 9.74 minutes |
| Total picker idle time | 20.89 minutes | 18.67 minutes |
| Final completion-time offset from shift end | 22.00 minutes | 19.85 minutes |

The notebook does not set a random seed, so results will vary slightly each time it is run.

## Tools

- Python
- NumPy
- pandas
- SciPy
- Jupyter Notebook

## Run the Notebook

Install the required packages:

```bash
pip install numpy pandas scipy jupyter
```

Open `Warehouse_picking_simulation.ipynb` in Jupyter Notebook or VS Code and run the cells in order.

## Current Scope

This notebook implements the single-picker baseline with 24 orders, uniform 15–25 minute interarrival times, and normally distributed picking times with a 20-minute mean and 6-minute standard deviation. The Exercise 4.3 slide also asks for scenarios with two pickers and a 3.5-minute average picking time. Those comparisons are not present in this notebook yet.
