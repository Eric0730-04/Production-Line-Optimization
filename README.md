# Production Line Optimization – Merton Truck Company

## Project Overview

This project analyzes the production planning problem faced by the Merton Truck Company and develops a linear programming model to determine the optimal production mix for two truck models: Model 101 and Model 102.

The company operates under limited manufacturing capacity across four departments:

- Engine Assembly
- Metal Stamping
- Model 101 Assembly
- Model 102 Assembly

The goal is to determine how many units of each truck model should be produced in order to maximize monthly contribution while satisfying all production capacity constraints.

The analysis was implemented in Microsoft Excel using Solver and sensitivity analysis.

---

## Business Problem

Merton Truck Company manufactures two specialized truck models, Model 101 and Model 102.

Management was concerned about the company's financial performance and considered several alternatives, including:

- Changing the product mix
- Reducing or eliminating Model 101 production
- Increasing production capacity
- Outsourcing engine assembly
- Introducing additional production requirements

Because each truck model consumes different amounts of manufacturing capacity, the problem can be formulated as a constrained optimization problem.

---

## Optimization Model

### Decision Variables

- **x₁** = Number of Model 101 trucks produced per month
- **x₂** = Number of Model 102 trucks produced per month

### Objective Function

The objective is to maximize total monthly contribution:

**Maximize:**

`3,000x₁ + 5,000x₂`

where:

- Model 101 contribution = **$3,000 per truck**
- Model 102 contribution = **$5,000 per truck**

### Capacity Constraints

| Production Department | Model 101 | Model 102 | Monthly Capacity |
|---|---:|---:|---:|
| Engine Assembly | 1 hr | 2 hrs | 4,000 hrs |
| Metal Stamping | 2 hrs | 2 hrs | 6,000 hrs |
| Model 101 Assembly | 2 hrs | 0 hrs | 5,000 hrs |
| Model 102 Assembly | 0 hrs | 3 hrs | 4,500 hrs |

The corresponding linear programming constraints are:

`x₁ + 2x₂ ≤ 4,000`

`2x₁ + 2x₂ ≤ 6,000`

`2x₁ ≤ 5,000`

`3x₂ ≤ 4,500`

`x₁, x₂ ≥ 0`

---

## Optimal Production Plan

Using Excel Solver, the optimal monthly production mix is:

| Truck Model | Optimal Production |
|---|---:|
| Model 101 | **2,000 units** |
| Model 102 | **1,000 units** |

This results in a maximum monthly contribution of:

**$11,000,000**

At the optimal solution:

- Engine Assembly is fully utilized
- Metal Stamping is fully utilized
- Model 101 Assembly has excess capacity
- Model 102 Assembly has excess capacity

---

## Sensitivity Analysis

Excel Solver's sensitivity report was used to evaluate the economic value of additional manufacturing capacity.

### Shadow Prices

| Constraint | Shadow Price |
|---|---:|
| Engine Assembly | **$2,000 / machine-hour** |
| Metal Stamping | **$500 / machine-hour** |
| Model 101 Assembly | $0 |
| Model 102 Assembly | $0 |

The engine assembly constraint has the highest shadow price, indicating that it is the most valuable production bottleneck.

An additional hour of engine assembly capacity increases the optimal contribution by approximately **$2,000**, as long as the change remains within the allowable sensitivity range.

---

## Additional Scenario Analysis

The project also evaluates a management requirement that:

> Model 101 production must be at least three times Model 102 production.

This introduces the additional constraint:

`x₁ ≥ 3x₂`

or equivalently:

`x₁ - 3x₂ ≥ 0`

Under this restriction, the optimal production plan becomes:

| Truck Model | Production |
|---|---:|
| Model 101 | **2,250 units** |
| Model 102 | **750 units** |

This scenario demonstrates how management or strategic constraints can change the mathematically optimal production plan.

---

## Tools & Techniques

- Microsoft Excel
- Excel Solver
- Linear Programming
- Constrained Optimization
- Product Mix Optimization
- Sensitivity Analysis
- Shadow Price Analysis
- Capacity Planning
- Scenario Analysis

---

## Files

- `Merton Truck Case Analysis.xlsx` – Excel optimization model, Solver results, and sensitivity analysis
- `Merton Truck Case.pdf` – Case background and problem description

---

## Key Takeaways

This project demonstrates how linear programming can support production and operations decisions by:

1. Identifying the optimal product mix
2. Detecting production bottlenecks
3. Quantifying the value of additional capacity
4. Evaluating the impact of management constraints
5. Translating operational constraints into actionable business decisions
