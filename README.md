
# Business Decision Optimisation & Demand Forecasting

### Production Planning | Transportation Modelling | Predictive & Prescriptive Analytics

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)
![Linear Programming](https://img.shields.io/badge/Linear_Programming-0078D4?style=flat)
![Forecasting](https://img.shields.io/badge/Demand_Forecasting-E67E22?style=flat)
![Operations Research](https://img.shields.io/badge/Operations_Research-6C3483?style=flat)
![Business Analytics](https://img.shields.io/badge/Business_Analytics-34495E?style=flat)


> **Academic Project | University of Essex**
>
> Originally completed as an individual coursework assignment for the BE281 – Data-Driven Decision Making module, as part of my MSc in International Logistics and Supply Chain Management at the University of Essex, United Kingdom, in December 2024.
>
> Subsequently documented and organised as a professional analytics portfolio project, preserving the original academic analysis while incorporating additional business interpretations and methodological observations.


## Project Overview

This project explores the application of quantitative analytical techniques to business decision-making across manufacturing, logistics, distribution and retail operations.

It combines mathematical optimisation, spreadsheet modelling and statistical forecasting to address three distinct business problems:

- Minimising manufacturing costs through optimal production planning.
- Developing a transportation cost model under supply and demand constraints.
- Forecasting retail product demand using historical sales data.

The project demonstrates how predictive and prescriptive analytics can support operational efficiency, resource allocation, capacity planning and evidence-based managerial decisions.

---

## Business Objectives

| Business Area | Objective | Analytical Approach |
|---|---|---|
| Manufacturing | Minimise production costs while satisfying operational constraints | Linear Programming |
| Logistics & Distribution | Formulate a cost-minimising transportation model | Transportation Modelling |
| Retail Operations | Forecast short-term product demand | Single Exponential Smoothing |
| Management Decision-Making | Translate analytical findings into actionable recommendations | Business Analysis |

---

## Key Findings at a Glance

| Performance Indicator | Result |
|---|---:|
| Minimum production cost | £20 |
| Optimal integer production combinations | 4 |
| Total manufacturing capacity in transportation case | 9,000 units |
| Total distribution demand | 10,000 units |
| Supply shortfall | 1,000 units |
| Maximum achievable demand fulfilment | 90% |
| Best-performing tested smoothing constant | 0.7 |
| Reported Product A MAPE | 1.63% |
| Reported Product B MAPE | 0.60% |

Forecasting accuracy figures are retained from the original academic analysis and have not been independently recalculated.

---

## Tools & Analytical Techniques

| Tool / Technique | Application |
|---|---|
| Microsoft Excel | Spreadsheet modelling and quantitative analysis |
| Excel Solver | Constrained production optimisation |
| Simplex LP | Linear programming optimisation |
| SUMPRODUCT | Cost and resource utilisation calculations |
| Graphical Optimisation | Feasible region and corner-point evaluation |
| Transportation Modelling | Distribution network and capacity analysis |
| Single Exponential Smoothing | Short-term demand forecasting |
| MAD, MAPE and MSE | Forecast performance evaluation |
| Data Visualisation | Communication of analytical findings |

---

## Analytical Workflow

```mermaid
flowchart TD
    A[Business Problem Definition] --> B[Input Data and Constraints]
    B --> C[Mathematical and Spreadsheet Modelling]
    C --> D[Production Optimisation]
    C --> E[Transportation Modelling]
    C --> F[Demand Forecasting]
    D --> G[Results and Performance Evaluation]
    E --> G
    F --> G
    G --> H[Business Insights]
    H --> I[Management Recommendations]
```

---

## 1. Production Cost Optimisation

### Business Problem

A manufacturing workshop produces two styles of tables. Each product requires different levels of assembling, painting and finishing resources.

The objective is to identify a production mix that minimises total manufacturing costs while satisfying the specified operational constraints.

### Model Inputs

| Parameter | Style 1 | Style 2 | Resource Constraint |
|---|---:|---:|---|
| Assembling hours per unit | 2 | 1 | Minimum 10 hours |
| Painting hours per unit | 1 | 0 | Minimum 2 hours |
| Finishing hours per unit | 8 | 4 | Maximum 80 hours |
| Production cost per unit | £4 | £2 | Minimise total cost |

### Mathematical Model

**Decision variables**

- x₁ = Number of Style 1 tables produced.
- x₂ = Number of Style 2 tables produced.

**Objective function**

$$
\min Z = 4x_1 + 2x_2
$$

**Subject to**

$$
2x_1+x_2 \geq 10
$$

$$
x_1 \geq 2
$$

$$
8x_1+4x_2 \leq 80
$$

$$
x_1,x_2 \in \mathbb{Z}_{\geq 0}
$$

### Graphical Optimisation

The graphical method was used to identify the feasible region, evaluate its corner points and determine the minimum achievable production cost.

![Production Feasible Region](03_Visuals/production_feasible_region.png)

### Excel Solver Analysis

The mathematical model was implemented in Microsoft Excel using decision variables, objective function coefficients, resource constraints and SUMPRODUCT calculations.

Excel Solver was configured to minimise production costs using the Simplex LP method with integer decision variables.

![Excel Solver Results](03_Visuals/excel_solver_results.png)

### Optimisation Results

The minimum achievable production cost is **£20**.

A subsequent review of the mathematical model identifies four optimal integer production combinations:

| Style 1 | Style 2 | Total Tables | Production Cost |
|---:|---:|---:|---:|
| 2 | 6 | 8 | £20 |
| 3 | 4 | 7 | £20 |
| 4 | 2 | 6 | £20 |
| 5 | 0 | 5 | £20 |

All four combinations satisfy the specified constraints and achieve the same minimum production cost.

### Business Insights

- Multiple production combinations can achieve identical minimum costs.
- Cost minimisation alone does not determine a unique production strategy.
- Producing only Style 1 tables may simplify operations.
- A mixed production strategy provides greater product variety and potentially higher unit output at the same modelled cost.
- Customer demand, product profitability and operational complexity should inform the final production decision.

### Management Recommendation

Select the production combination that best aligns with customer demand and operational priorities while maintaining the minimum production cost.

Where additional business information is available, incorporate profitability, demand requirements and production changeover costs into the optimisation model.

---

## 2. Transportation & Distribution Modelling

### Business Problem

A British manufacturing company distributes products from two factories to three regional distribution centres.

The objective is to formulate a transportation model that minimises distribution costs while considering factory capacities and regional demand requirements.

### Distribution Network

![Transportation Network](03_Visuals/transportation_network.png)

### Transportation Cost Matrix

| Factory | Swansea | Sheffield | Edinburgh | Supply Capacity |
|---|---:|---:|---:|---:|
| Hull | £6 | £2 | £5 | 5,000 |
| Exeter | £3 | £5 | £8 | 4,000 |
| **Demand** | **3,000** | **4,000** | **3,000** | |

Transportation costs are expressed per unit.

### Mathematical Model

Let xᵢⱼ represent the quantity transported from factory i to distribution centre j.

**Objective function**

$$
\min Z = 6x_{11}+2x_{12}+5x_{13}+3x_{21}+5x_{22}+8x_{23}
$$

**Supply constraints**

$$
x_{11}+x_{12}+x_{13} \leq 5000
$$

$$
x_{21}+x_{22}+x_{23} \leq 4000
$$

**Demand constraints**

$$
x_{11}+x_{21}=3000
$$

$$
x_{12}+x_{22}=4000
$$

$$
x_{13}+x_{23}=3000
$$

**Non-negativity constraint**

$$
x_{ij} \geq 0
$$

### Supply–Demand Analysis

| Metric | Result |
|---|---:|
| Total available supply | 9,000 units |
| Total customer demand | 10,000 units |
| Supply deficit | 1,000 units |
| Maximum demand fulfilment | 90% |
| Unfulfilled demand | 10% |

The original transportation problem is infeasible under its full-demand constraints because total manufacturing capacity is insufficient to satisfy total distribution demand.

### Excel Transportation Model

The accompanying Excel workbook demonstrates spreadsheet-based transportation modelling, including:

- Route-level transportation costs.
- Shipment allocation variables.
- Factory capacity calculations.
- Distribution centre receipts.
- Remaining demand calculations.
- Total transportation cost using SUMPRODUCT.

[Explore the Excel Transportation Model](02_Excel_Model/Transportation_Allocation_Model.xlsx)

The workbook represents an illustrative allocation scenario rather than a verified cost-optimal transportation solution.

### Business Insights

- Insufficient production capacity creates a structural supply chain bottleneck.
- Transportation optimisation alone cannot eliminate a manufacturing capacity deficit.
- Demand fulfilment and transportation cost must be evaluated together.
- Distribution priorities become particularly important when available supply is constrained.
- Identifying model infeasibility is an essential part of operational decision-making.

### Management Recommendations

- Evaluate the feasibility of increasing production capacity by 1,000 units.
- Consider alternative sourcing or external manufacturing.
- Prioritise distribution based on service-level commitments and customer importance.
- Introduce explicit shortage variables and shortage penalties into future optimisation models.
- Reassess transportation allocations after resolving or formally modelling the capacity deficit.

---

## 3. Retail Demand Forecasting

### Business Problem

A supermarket recorded 30 months of historical sales for two products.

The objective was to develop short-term demand forecasts for the subsequent three months to support inventory planning and replenishment decisions.

### Forecasting Methodology

Single Exponential Smoothing (SES) was applied to compare the responsiveness of forecasts under different smoothing constants.

The standard SES level update is:

$$
L_t = \alpha A_t + (1-\alpha)L_{t-1}
$$

Where:

- Lₜ = Smoothed level at period t.
- Aₜ = Actual demand at period t.
- Lₜ₋₁ = Previous smoothed level.
- α = Smoothing constant.

Three smoothing constants were evaluated:

| Alpha | Forecast Characteristics |
|---:|---|
| 0.3 | Greater smoothing and lower responsiveness |
| 0.5 | Moderate responsiveness |
| 0.7 | Greater emphasis on recent observations |

### Forecast Performance Metrics

The original analysis compared forecasting performance using:

- Mean Absolute Deviation (MAD).
- Mean Absolute Percentage Error (MAPE).
- Mean Squared Error (MSE).

### Product A – Forecast Comparison

![Product A Demand Forecast](03_Visuals/product_a_forecast.png)

The original analysis indicates that higher smoothing constants responded more closely to changes in observed sales, while lower smoothing constants produced smoother estimates with greater lag.

### Product B – Forecast Comparison

![Product B Demand Forecast](03_Visuals/product_b_forecast.png)

A similar pattern was observed for Product B, with the higher smoothing constant tracking historical sales movements more closely.

### Reported Forecast Accuracy

| Product | Alpha | MAD | MAPE | MSE |
|---|---:|---:|---:|---:|
| A | 0.3 | 15.4 | 5.57% | 334.8 |
| A | 0.5 | 8.6 | 3.18% | 122.8 |
| A | 0.7 | 4.4 | 1.63% | 34.9 |
| B | 0.3 | 7.3 | 1.85% | 76.8 |
| B | 0.5 | 4.4 | 1.12% | 26.9 |
| B | 0.7 | 2.3 | 0.60% | 7.3 |

![Forecast Accuracy Comparison](03_Visuals/forecast_accuracy_comparison.png)

Among the tested smoothing constants, alpha = 0.7 produced the lowest reported error metrics for both products.

### Business Insights

- The reported analysis suggests that recent sales observations were particularly influential.
- Lower smoothing constants showed greater lag during periods of changing demand.
- Forecast responsiveness can influence inventory replenishment decisions.
- Product-specific demand patterns should inform forecasting model selection.
- Historical fit does not necessarily guarantee future forecasting accuracy.

### Management Recommendations

- Use historical sales data to support replenishment planning.
- Regularly update forecasts as new sales observations become available.
- Validate forecasting models using unseen historical periods before operational deployment.
- Monitor forecast errors and adjust model parameters where necessary.
- Consider Holt's method or Holt-Winters forecasting when significant trend or seasonality is present.

---

## Consolidated Business Recommendations

| Business Area | Recommended Action | Expected Business Benefit |
|---|---|---|
| Production Planning | Evaluate alternative cost-optimal production mixes | Cost efficiency and operational flexibility |
| Capacity Management | Address the identified supply deficit | Improved demand fulfilment |
| Distribution Planning | Optimise allocations under realistic supply constraints | Improved resource allocation |
| Inventory Management | Incorporate validated demand forecasts into replenishment planning | Reduced stockout and overstock risk |
| Forecasting | Monitor forecast accuracy and compare alternative models | Improved planning reliability |
| Decision-Making | Combine quantitative models with commercial and operational considerations | Better-informed management decisions |

The expected benefits represent potential business outcomes rather than measured implementation results.

---

## Analytical Skills Demonstrated

### Predictive Analytics

- Time-series analysis.
- Demand forecasting.
- Smoothing parameter comparison.
- Forecast error evaluation.

### Prescriptive Analytics

- Linear programming.
- Objective function formulation.
- Constraint modelling.
- Feasible region analysis.
- Alternative optimal solution identification.
- Spreadsheet-based optimisation.

### Supply Chain & Operations Analytics

- Production planning.
- Capacity analysis.
- Transportation modelling.
- Distribution network analysis.
- Supply–demand balancing.
- Inventory planning.

### Business Analysis

- Business problem definition.
- Quantitative decision support.
- Identification of operational constraints.
- Interpretation of analytical results.
- Management recommendations.
- Communication of technical findings.

---

## Repository Structure

```text
business-decision-optimisation-and-demand-forecasting/
│
├── 01_Project_Report/
│   └── Business_Decision_Making_Report.pdf
│
├── 02_Excel_Model/
│   └── Transportation_Allocation_Model.xlsx
│
├── 03_Visuals/
│   ├── production_feasible_region.png
│   ├── excel_solver_results.png
│   ├── transportation_network.png
│   ├── forecast_accuracy_comparison.png
│   ├── product_a_forecast.png
│   └── product_b_forecast.png
│
└── README.md
```

---

## Project Deliverables

| Deliverable | Description |
|---|---|
| [Project Report](01_Project_Report/Business_Decision_Making_Report.pdf) | Original academic analysis, mathematical models, methodologies and management recommendations |
| [Excel Transportation Model](02_Excel_Model/Transportation_Allocation_Model.xlsx) | Spreadsheet-based transportation allocation and cost model |
| [Analytical Visuals](03_Visuals/) | Optimisation graphs, Solver results, transportation network and forecasting comparisons |
| README | Consolidated business context, analytical findings and portfolio documentation |

---

## Methodological Limitations & Portfolio Notes

This repository preserves an academic project originally completed in December 2024.

The following limitations are acknowledged to maintain analytical transparency:

- The original production optimisation and demand forecasting Excel workbooks are no longer available.
- The original retail sales dataset is unavailable.
- The production optimisation model has four optimal integer combinations, although the original report primarily highlighted two corner-point solutions.
- The transportation model cannot satisfy all original demand constraints because total supply is insufficient.
- The available transportation workbook represents an illustrative allocation scenario, not a verified optimal solution.
- The original forecasting analysis used assumptions about future sales that differ from standard multi-period SES forecasting, which normally produces a constant forecast beyond the final observed period.
- Reported forecasting error metrics cannot be independently reproduced or verified without the original dataset and workbook.
- No independent out-of-sample forecasting validation is demonstrated in the available materials.

The portfolio documentation distinguishes original academic findings from subsequent mathematical observations and recommended methodological improvements.

The original report has been retained with personal academic identification details redacted.

---

## How to Explore This Project

For a quick review:

1. Review the **Key Findings at a Glance** section.
2. Explore the production optimisation and transportation models.
3. Review the forecasting charts and reported accuracy metrics.
4. Download the Excel transportation workbook to examine the spreadsheet calculations.
5. Read the full project report for detailed methodology and original academic analysis.
6. Review the consolidated business recommendations and methodological limitations.

---

## Academic Context

| Detail | Information |
|---|---|
| Institution | University of Essex |
| Business School | Essex Business School |
| Programme | MSc International Logistics and Supply Chain Management |
| Module | BE281 – Data-Driven Decision Making |
| Project Type | Individual Academic Project |
| Original Completion | December 2024 |

Academic references and methodological sources are documented in the accompanying project report.

---

## Conclusion

This project demonstrates how mathematical optimisation, spreadsheet modelling and demand forecasting can be applied to manufacturing, logistics and retail decision-making.

By combining predictive and prescriptive analytical techniques, the project highlights the importance of identifying operational constraints, evaluating alternative decisions and translating quantitative findings into practical business recommendations.

It also demonstrates that effective analytics requires more than generating numerical results: model feasibility, data quality, business context and methodological limitations must be considered before implementing analytical recommendations.

---

## Author

**Vishnu Narayanan Girishbabu**

MSc International Logistics and Supply Chain Management  
University of Essex, United Kingdom

Professional background in logistics, operations management and business analytics, with an interest in applying data-driven approaches to business performance, supply chain efficiency and operational decision-making.

- [LinkedIn](https://www.linkedin.com/in/vishnu-narayanan-girishbabu-755905194/)
- [GitHub Portfolio](https://github.com/vishnungirish)

---


*This repository forms part of my professional analytics portfolio, showcasing the practical application of postgraduate academic knowledge in quantitative analysis, operations research, predictive and prescriptive analytics, and evidence-based business decision-making.*

