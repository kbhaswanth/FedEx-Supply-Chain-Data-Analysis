# FedEx Supply Chain Data Analysis

## Project Overview

This project focuses on analyzing FedEx logistics and supply chain data to understand shipment performance, delivery delays, freight costs, and operational efficiency.

The objective is to identify patterns, bottlenecks, and opportunities for improving delivery timelines and reducing logistics costs through data analysis and visualization.

## Business Context

FedEx Logistics manages a complex global supply chain involving shipments across various regions, countries, and industries.

The dataset provides an in-depth look at logistics processes, including:

- Purchase order information
- Shipment methods
- Vendor agreements (INCO terms)
- Delivery schedules
- Product-specific details such as item descriptions and dosage forms

Effective management of these processes helps ensure timely delivery, minimize freight costs, and improve customer satisfaction.

With the growth of e-commerce and global distribution, logistics companies must continuously optimize their operations to maintain a competitive advantage.

## Project Objectives

- Understand shipment and logistics performance.
- Analyze delivery delays and on-time deliveries.
- Identify patterns across shipment modes and countries.
- Examine vendor and shipment-related factors.
- Analyze freight costs and shipment weights.
- Identify operational bottlenecks and opportunities for improvement.
- Generate meaningful business insights through visualizations.

## Dataset Description

The dataset contains logistics and shipment-related information.

Important attributes include:

| Column                       | Description                                 |
| ---------------------------- | ------------------------------------------- |
| ID                           | Unique identifier for each logistics record |
| Project Code                 | Code representing the project or initiative |
| PQ #                         | Price Quotation reference number            |
| PO / SO #                    | Purchase Order or Sales Order reference     |
| ASN/DN #                     | Advanced Shipment Notice or Delivery Note   |
| Country                      | Destination country                         |
| Managed By                   | Team managing the project                   |
| Fulfill Via                  | Method of fulfillment                       |
| Vendor INCO Term             | International commercial shipping agreement |
| Shipment Mode                | Transportation mode, such as Air or Ocean   |
| PQ First Sent to Client Date | Date the quotation was first sent           |
| PO Sent to Vendor Date       | Date the purchase order was sent            |
| Scheduled Delivery Date      | Planned delivery date                       |
| Weight (Kilograms)           | Shipment weight                             |
| Freight Cost (USD)           | Shipping cost in US dollars                 |
| Line Item Insurance (USD)    | Insurance cost for the shipment item        |

Additional product-related fields include Brand, Dosage, Dosage Form, Unit of Measure, Line Item Quantity, Line Item Value, Pack Price, Unit Price, Manufacturing Site, and First Line Designation.

## Tools and Technologies

The project uses Python and the following libraries:

- **Pandas:** Data manipulation, cleaning, and analysis.
- **NumPy:** Numerical computations and array handling.
- **Matplotlib:** Static data visualizations.
- **Seaborn:** Statistical visualizations.
- **Plotly:** Interactive and dynamic visualizations.
- **Jupyter Notebook:** Data analysis and documentation.

## Project Workflow

1. Understand the business problem and project requirements.
2. Explore the dataset and understand its structure.
3. Perform data cleaning and preprocessing.
4. Handle and investigate missing values.
5. Perform exploratory data analysis (EDA).
6. Analyze shipment performance and delivery trends.
7. Create visualizations to identify patterns.
8. Interpret results and generate business insights.
9. Prepare the final project summary and documentation.

## Expected Business Outcomes

- Better understanding of shipment performance.
- Identification of delivery delays and operational bottlenecks.
- Improved visibility into freight costs.
- Understanding of shipment patterns across countries and transportation modes.
- Data-driven insights to support supply chain decisions.

## Project Structure

```text
project_3/
│
├── code/
│   └── Jupyter notebooks and analysis files
│
├── Data/
│   └── Dataset files (if permitted to share)
│
├── requirements.txt
├── .gitignore
└── README.md
```

## Conclusion

This project demonstrates the use of Python-based data analysis and visualization techniques to explore logistics and supply chain operations.

The analysis aims to transform shipment data into meaningful insights that can help improve delivery performance, understand logistics costs, and support better operational decisions.
