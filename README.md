# Optimal Inventory Control with Linear Programming

> **Context:** Coursework project from my M.Sc. Supply Chain Management at SRH University of Applied Sciences, Hamburg (Operations Research, Nov–Dec 2024).

A linear programming model that plans monthly order quantities for four products (Berry Juice, Mango Smoothie, Apple Cider, Orange Soda). It minimises ordering and holding costs while meeting demand and staying within storage capacity. Built in Python with `cvxpy`.

**Interactive demo:** [optimal-inventory-control-studio.lovable.app](https://optimal-inventory-control-studio.lovable.app), an independent 2026 rebuild on synthetic data ([code](https://github.com/harshpatil01/optimal-inventory-control-studio)).

## The model

For each product and month *t*:

- **Decision variables:** order quantity `x_t`, ending inventory `I_t`
- **Objective:** minimise Σ (ordering cost × `x_t` + holding cost × `I_t`)
- **Constraints:**
  - inventory balance: `I_t = I_(t-1) + x_t − demand_t`
  - storage capacity: `I_t ≤ capacity`
  - non-negativity: `x_t, I_t ≥ 0`

## What's in this repository

```plaintext
Optimal Inventory Control Using Linear Programming/
├── Inventory_Dataset_Analysis.ipynb          # model, solving and charts
├── Inventory.xlsx                            # input data (demand, capacity, initial stock)
├── Optimal_Inventory_Control_Presentation.pptx
├── README.md                                 # step-by-step project write-up
└── Results/
    ├── optimal_inventory_control_results.csv # month-by-month orders, inventory, cost
    ├── <Product>_Demand_vs_Order.png
    └── <Product>_Inventory_Levels.png
```

## Tools

Python (`cvxpy`, `pandas`, `matplotlib`), Jupyter, Excel, PowerPoint.

## How to run

```bash
git clone https://github.com/harshpatil01/Inventory-Optimization-LP.git
cd "Inventory-Optimization-LP/Optimal Inventory Control Using Linear Programming"
pip install cvxpy pandas matplotlib openpyxl sympy jupyter
jupyter notebook Inventory_Dataset_Analysis.ipynb
```

Run all cells. Results are written to `optimal_inventory_control_results.csv`.

## License

Code is released under the [MIT License](LICENSE). Datasets keep their original source licences.
