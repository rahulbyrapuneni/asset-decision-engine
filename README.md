# Asset Decision Engine

**Should you keep your current vehicle or replace it?**

This Python project estimates the total cost of each choice over several years, then uses a Monte Carlo simulation to show how often each one comes out cheaper when repair bills are uncertain.

## What it calculates

| Cost | Keep | Replace |
|---|:---:|:---:|
| Depreciation | ✓ | ✓ |
| Maintenance, growing each year | ✓ | ✓ |
| Repairs, growing each year | ✓ | ✓ |
| Loan interest | | ✓ |
| Taxes and fees | | ✓ |

The program gives two answers:

1. **Fixed estimate:** compares the expected total cost of keeping and replacing.
2. **Simulation:** draws random repair costs from a lognormal distribution, 10,000 times by default, and reports how often each choice is cheaper, with average, median, and 90th percentile costs.

## Run it

```bash
git clone https://github.com/rahulbyrapuneni/asset-decision-engine.git
cd asset-decision-engine
python -m pip install numpy
python main.py
```

To try your own numbers, edit `inputs.py`.

## Example result

With the sample inputs (a $22,000 current vehicle, a $38,000 replacement, and a 5-year period):

| | Keep | Replace |
|---|---:|---:|
| Depreciation | $10,389.90 | $15,561.38 |
| Maintenance | $8,799.90 | $3,791.43 |
| Repairs | $4,103.52 | $1,011.36 |
| Loan interest | – | $4,715.41 |
| Taxes and fees | – | $2,500.00 |
| **Total** | **$23,293.31** | **$27,579.57** |

The fixed estimate recommends **keeping** the vehicle, saving about $4,286. In one simulation run, keeping was cheaper more than 99% of the time. Simulation results vary slightly between runs because no random seed is set.

## Project files

| File | Purpose |
|---|---|
| `inputs.py` | Vehicle, loan, and analysis settings |
| `main.py` | Runs the analysis and prints the results |
| `depreciation_model.py` | Future value and yearly depreciation |
| `maintenance_model.py` | Yearly and total maintenance |
| `repair_model.py` | Expected yearly and total repairs |
| `financial_model.py` | Loan payments, interest, and total costs |
| `repair_simulation.py` | One random repair cost |
| `monte_carlo.py` | Repeated repair simulations |
| `decision_simulation.py` | Compares keep and replace across simulations |

## Limitations

- The sample inputs are illustrative, not market data.
- Only repair costs are random. Depreciation, maintenance, and loan costs are fixed.
- Fuel, insurance, and the opportunity cost of the down payment are not included.
- Loan interest is counted for the full loan term, even if the analysis period is shorter.
