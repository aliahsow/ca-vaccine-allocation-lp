# ca-vaccine-allocation-lp
# Optimizing Equitable Vaccine Distribution: A Two-Wave Linear Programming Approach for California

Inspired by the Biden administration's 100-day vaccine rollout plan, this project uses linear programming (LP) in Python (PuLP with the CBC solver) to allocate a fixed supply of COVID-19 vaccine doses across all 58 California counties (39,356,104 total residents). The main goal is to evaluate the trade-off between setting a minimum universal coverage floor for every county and weighting allocations toward more vulnerable communities using the CDC Social Vulnerability Index (SVI 2020).

## How It Works

The model splits the distribution into two sequential waves:

1. **Wave 1 (Equity-Weighted):** Allocates the first batch of doses to maximize equity-weighted coverage, making sure every county hits at least the minimum coverage floor.
2. **Wave 2 (Remaining Capacity):** Distributes the leftover doses up to each county's remaining capacity cap (`total_cap * P_i - x_i*`).

Because the total dose supply stays the same across runs (`23.6M` doses for `39.36M` people), **the statewide average coverage is always `60.0%`**. Changing the settings doesn't change how many total people get vaccinated. It just changes *how* those doses are spread across counties.

## Scenarios & SVI Weights

I ran six scenarios to compare different universal coverage floors and two different CDC SVI equity weights:

* **General Equity (`RPL_THEMES`):** Uses the overall SVI percentile ranking across all four themes.
* **Targeted Equity** ((`RPL_THEME1 + RPL_THEME3) / 2`): Averages Socioeconomic Status (RPL_THEME1, covering poverty, unemployment, housing cost burden, and education) and RPL_THEME3 to weight allocations toward vulnerable communities.

### A Quick Note on Pareto Optimality

Since total supply, the universal floor, and the capacity cap (`total_cap * P_i - x_i*`) are fixed, every run from `solve_two_wave_allocation` is **Pareto-optimal**. In short, you can't boost one county's coverage without taking doses from another county or breaking a constraint. Raising the universal floor limits how much Wave 1 can concentrate in higher-SVI counties, so picking a "best" scenario really comes down to policy priorities rather than cutting waste.

## Data Used

* **Population:** U.S. Census Bureau county population estimates, filtered to California (`58` counties).
* **Vulnerability:** CDC/ATSDR Social Vulnerability Index (SVI 2020). Any missing values (`-999`) are filled in with the column median before running the solver.

## Setup & Requirements

You'll need Python 3.9+ and a few standard libraries:

* `pulp` (comes with the default CBC solver)
* `pandas`, `numpy`
* `matplotlib` (for the stacked allocation charts)

```bash
pip install pulp pandas numpy matplotlib jupyter
```

## How to Run It

1. Clone this repo and make sure the Census and CDC SVI CSV files are in the right folder.
2. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
3. Hit **Kernel → Restart & Run All** so the data cleaning, LP runs for all six scenarios, and charts all execute in order.

## Files

* `*.ipynb`: The main notebook with data prep, `solve_two_wave_allocation`, `SLIDE_SCENARIOS`, and the plotting code.
* `README.md`: Project overview and how to run it.
