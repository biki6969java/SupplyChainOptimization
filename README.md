# Supply Chain Optimization

This project builds and solves a linear programming model for a multi-stage supply chain using Python, `pandas`, and Google OR-Tools.

The script reads supplier, factory, product, and customer data from an Excel workbook, minimizes total supply chain cost, and prints the optimal sourcing, production, delivery, and unit-cost breakdowns.

## Project Files

- `code.py` - main optimization script
- `Data.xlsx` - input workbook containing all model data
- `tempCodeRunnerFile.py` - temporary editor-generated file, not required for the project

## What the Model Optimizes

The model minimizes total cost across:

- raw material purchasing
- raw material shipping from suppliers to factories
- production at factories
- shipping finished goods from factories to customers

## Input Data

The script expects `Data.xlsx` to contain these sheets:

- `Supplier stock`
- `Raw material costs`
- `Raw material shipping`
- `Product requirements`
- `Production capacity`
- `Customer demand`
- `Production cost`
- `Shipping costs`

Missing values in several sheets are filled with `0` before optimization.

## Constraints Included

The optimization model enforces:

- factories must produce at least as much as they ship
- customer demand must be exactly satisfied
- supplier stock limits cannot be exceeded
- factories must order enough raw material for planned production
- factory production capacity cannot be exceeded

## Requirements

Install Python 3.9+ and these packages:

```bash
pip install pandas ortools openpyxl
```

## How To Run

From the project folder:

```bash
python code.py
```

## Output

When the model solves successfully, the script prints:

- factories, materials, suppliers, products, and customers detected from the workbook
- optimal overall cost
- supplier-wise order quantities and bills
- production volume and manufacturing cost per factory
- shipment quantities and shipping cost per customer
- material bifurcation and estimated cost per unit

## Notes

- `code.py` uses the GLOP linear programming solver from OR-Tools.
- The script currently prints results to the console and does not save them to a file.
- `tempCodeRunnerFile.py` appears to be a temporary scratch file and can be ignored or removed if not needed.

## Possible Next Improvements

- add a `requirements.txt`
- wrap the script in functions for easier testing
- export optimization results to Excel or CSV
- add validation for missing or incorrectly named sheets
- handle infeasible models more explicitly
