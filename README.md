# Comparative Life Cycle Assessment of Manual and Electric Toothbrushes

A comparative Life Cycle Assessment (LCA) of manual and electric toothbrush systems in Italy, developed using **openLCA and the Environmental Footprint (EF) 3.1 impact assessment framework**.

The study evaluates environmental impacts across the product life cycle, from raw material extraction and manufacturing to distribution, use and end-of-life treatment. It also investigates alternative product-use and end-of-life scenarios through scenario and sensitivity analysis.

---

## 1. Project Overview

This project investigates the environmental performance of manual and electric toothbrush systems over a five-year reference period. The assessment examines differences in material composition, manufacturing requirements, electricity consumption, transportation and end-of-life management.

The analysis aims to identify the major environmental impact contributors, evaluate the influence of product-use assumptions and explore opportunities for reducing life-cycle environmental burdens.

## 2. Research Objectives

- Compare the environmental impacts of manual and electric toothbrush systems.
- Identify key environmental hotspots across life-cycle stages.
- Analyse the contribution of raw materials, manufacturing, transportation, use and end-of-life processes.
- Evaluate alternative product-use and end-of-life scenarios.
- Conduct sensitivity analysis to understand the influence of critical modelling assumptions.
- Identify potential opportunities for improving product sustainability.

## 3. Goal and Scope

| Parameter | Description |
|---|---|
| Study type | Comparative Life Cycle Assessment |
| Products | Manual and electric toothbrushes |
| Geographical scope | Italy |
| Reference period | 5 years |
| Functional unit | Oral hygiene for 50 people over 5 years |
| Assessment software | openLCA |
| Impact assessment framework | Environmental Footprint 3.1 (EF 3.1) |
| Assessment approach | Attributional LCA |

### System Boundary

The assessment considers the following life-cycle stages:

1. Raw material extraction and processing
2. Manufacturing and assembly
3. Transportation and distribution
4. Product use and electricity consumption
5. Collection, recycling, incineration, reuse and landfilling

## 4. Methodology

The assessment was developed through life-cycle inventory modelling and environmental impact assessment in openLCA.

### Life Cycle Inventory (LCI)

The inventory covers material and energy requirements associated with both toothbrush systems, including:

- Plastics: polypropylene (PP), PET and nylon 6.
- Other materials: silicone, steel, copper, nickel and electronic components.
- Manufacturing: injection moulding, rubber moulding, thermoforming and assembly.
- Transportation: long-distance and regional road freight.
- Use phase: toothbrush replacement and electricity consumption for charging.
- End of life: recycling, incineration, landfilling, WEEE treatment and reuse.

### Environmental Impact Assessment

The Environmental Footprint 3.1 framework was used to assess multiple environmental impact categories, including:

- Climate change
- Land use
- Human toxicity
- Resource use
- Acidification
- Water use
- Eutrophication
- Particulate matter
- Ozone depletion

### Scenario Analysis

Alternative scenarios (S1–S5) were evaluated to investigate how changes in product replacement, charging infrastructure and end-of-life management influence environmental performance.

### Sensitivity Analysis

Sensitivity analysis was conducted to examine the effects of changes in key modelling assumptions, including charger electronics, charging station reuse and charger standby electricity consumption.

## 5. Key Findings

### Scenario S3: Manual vs Electric

| Indicator | Manual | Electric |
|---|---:|---:|
| Total impact (kg CO₂e per functional unit) | 110 | 253 |
| Raw material contribution (kg CO₂e) | 92 | 121 |
| Use-phase contribution (kg CO₂e) | 0 | 125 |

Under the modelled S3 assumptions, the electric toothbrush system generated approximately 2.3 times the climate change impact of the manual toothbrush system.

### Major Environmental Hotspots

**Manual toothbrush**
- Silicone: 39 kg CO₂e (35%).
- Polypropylene: 30 kg CO₂e (27%).
- PET blister packaging: 13 kg CO₂e (12%).

**Electric toothbrush**
- Electricity consumption: 125 kg CO₂e (49%).
- Electronics (PSU proxy): 54 kg CO₂e (21%).
- Polypropylene: 19 kg CO₂e (7%).

The results indicate that material composition is a major contributor to manual toothbrush impacts, whereas electricity consumption and electronic components are important contributors to electric toothbrush impacts.

*Note: These are modelled results for the specified functional unit and scenario, not universal product comparisons.*

## 6. Visualisations and Results

### 6.1 Contribution Analysis

![Contribution Analysis](Figures/Contribution_Analysis.png)

### 6.2 Environmental Impact Comparison

![Environmental Impact Ratio](Figures/Environmental_Impact_Ratio.png)

### 6.3 Scenario Comparison

![Scenario Comparison](Figures/Scenario_Comparison.png)

### 6.4 Sensitivity Analysis

![Sensitivity Analysis](Figures/Sensitivity_Analysis.png)

### 6.5 Life-Cycle Stage Contribution

![Life Cycle Stage Contribution](Figures/Life_Cycle_Stage_Contribution.png)

### 6.6 System Boundary

![System Boundary Flowchart](Figures/System_Boundary_Flowchart.png)

### 6.7 Model Parameters

![Global Model Parameters](Figures/Global_Model_Parameters.png)

### 6.8 openLCA Process Network

![openLCA Process Network](Figures/openLCA_Process_Network_S3.png)

### 6.9 Sankey Diagram – Electric Toothbrush

![Sankey Electric Toothbrush](Figures/Sankey_Electric_Toothbrush_S3.png)

### 6.10 Sankey Diagram – Manual Toothbrush

![Manual Toothbrush Sankey](Figures/Sankey_Manual_Toothbrush_S3.png)

## 7. Tools and Technologies

- **openLCA:** Life Cycle Inventory modelling and environmental impact assessment.
- **Environmental Footprint 3.1:** Environmental impact assessment framework.
- **Excel:** Data organisation, calculations and results analysis.
- **Python:** Data analysis and visualisation.
- **GitHub:** Project documentation, version control and portfolio presentation.

## 8. Repository Structure

```text
Comparative-cycle-assessment-Toothbrush/
│
├── README.md
│
├── Data/
│
├── Figures/
│
├── Report/
│
└── OpenLCA_Model/
    ├── Configuration/
    ├── Flows/
    ├── Parameters/
    ├── Processes/
    └── Product_Systems/
```

## 9. Project Report

The detailed research report, including the assessment methodology, modelling assumptions, scenario results and environmental impact analysis, is available in the [`Report`](Report/) directory.

## 10. Limitations and Interpretation

The findings depend on the selected functional unit, geographical scope, inventory assumptions, background datasets and scenario configurations.

Certain electronic components and material processes use proxy datasets or modelling assumptions where directly representative datasets were not available. These assumptions should be considered when interpreting the comparative results.

The results represent the specific modelled systems and should not be generalised to all manual and electric toothbrush products.

## 11. Author and Project Information

**Project:** Comparative Life Cycle Assessment of Manual and Electric Toothbrushes

**Research focus:** Life Cycle Assessment, Environmental Impact Assessment, Sustainability Analytics and Scenario Modelling.

**Software:** openLCA

**Impact assessment framework:** EF 3.1

---

*This repository documents an academic LCA project and its associated model files, assumptions, visualisations and research findings.*
