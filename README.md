## 🚚 LOGIQ | Logistics & Transportation Performance Intelligence

Beyond Shipment Tracking: Measuring Delivery Performance, Fleet Productivity & Transportation Profitability

### 01. The Business Challenge

In logistics and transportation, business performance extends beyond the number of shipments delivered. Organizations must balance revenue generation, delivery reliability, transportation expenditure, fleet utilization, and customer service expectations.
A business may generate substantial shipment revenue while experiencing rising fuel costs, delivery delays, vehicle downtime, or inefficient fleet utilization.
This project introduces LOGIQ, an interactive Logistics & Transportation Performance Intelligence Dashboard developed using Microsoft Power BI.
Designed around a simulated logistics business environment, LOGIQ provides an integrated view of shipment performance, service delivery, transportation costs, and fleet productivity.
The solution transforms operational data into actionable intelligence, helping logistics managers identify performance gaps, monitor service-level targets, evaluate transportation profitability, and make informed operational decisions.

### 02 Dashboard Overview

The solution consists of three interconnected dashboard pages.

#### 1. Executive Overview
The Executive Overview consolidates the organization's major commercial and operational indicators into a single management interface.

![Logistics-Transportation-Analytics](Logistics-Analytics/Images/1-Executive_Overview.jpg)

**Key Performance Indicators:**
|KPI	| Performance |
|---------|---------|
| Total Shipments| 4,740 | 
| Total Revenue	| $3.35M | 
| Gross Margin	| 25.8% | 
| On-Time Delivery |	87.5% |

**Analytical Coverage:**
- Monthly revenue and gross margin trends.
- Shipment distribution by transportation mode.
- Revenue contribution by geographical region.
- Revenue distribution by product category.
- Quarterly revenue comparison against the previous year.
- Transportation carrier performance scorecard.

**Business Insights:**
- Road transportation accounts for 62.64% of total shipments.
- The FMCG category generates the highest product-category revenue at approximately $0.86M.
- South contributes approximately $997.51K in revenue, followed by North at $955.01K.
- Q4 records the highest quarterly revenue at $1.03M, while Q1 records the lowest at $0.72M.

#### 2. Delivery Reliability & Service Excellence
This page evaluates the effectiveness of the delivery process, focusing on punctuality, order completeness, transit duration, shipment damage, and the causes of delivery delays.

![Logistics-Transportation-Analytics](Logistics-Analytics/Images/2_Delivery_Performance.jpg)

**Key Performance Indicators:**
|KPI	| Performance |
|---------|---------|
| On-Time Delivery| 85.6% | 
| Perfect Order Rate	| 80.96% | 
| Average Transit Days | 4.08 | 
| Damage Rate |	2.32% |

**Analytical Coverage:**
- Monthly late shipment volumes and on-time delivery trends.
- Shipment delays by operational cause.
- On-time and in-full performance against service-level targets.
- Carrier delivery performance across quarters.
- Order-to-delivery conversion funnel.
- On-time delivery performance by origin hub.

**Business Insights:**
- Traffic congestion is the leading identified cause of late shipments.
- Warehouse dispatch is another significant source of delivery delays.
- December records the highest late shipment volume, with 184 delayed shipments.
- On-time delivery performance of 85.6% falls below the 92% target.
- In-full delivery performance of 96.8% exceeds the 95% target.

#### 3. Fleet Productivity & Cost Intelligence
This module examines the financial and operational efficiency of the transportation fleet. It connects transportation expenditure, fuel consumption, cost per shipment kilometre, vehicle utilization, empty mileage, downtime, and maintenance costs.

![Logistics-Transportation-Analytics](Logistics-Analytics/Images/3_Fleet_Transport_Cost.jpg)

**Key Performance Indicators:**
|KPI	| Performance |
|---------|---------|
| Total Transport Cost | $4.62M | 
| Cost per Shipment-km	| $0.70 | 
| Fleet Utilization | 74.5% | 
| Empty Kilometres |	14.82% |

**Analytical Coverage:**
- Monthly transportation costs and fuel expenditure.
- Transportation mode comparison based on cost and transit speed.
- Vehicle utilization against operational targets.
- Transportation cost per kilometre by product category and mode.
- Monthly downtime and maintenance cost trends.
- Vehicle-level maintenance expenditure and fleet utilization.

**Business Insights:**
- Trailer utilization stands at 78.5%, slightly exceeding the 78% target.
- Van utilization is 69.8%, below the same target.
- The analysis identifies differences in transportation costs across road, rail, air, and sea.
- Monthly transportation expenditure and fuel costs provide visibility into changing operating costs.
- Vehicle-level maintenance reporting helps identify assets with higher maintenance expenditure and downtime.

### Technology Stack
- Microsoft Power BI: Interactive dashboard development and operational reporting.
- DAX: Development of logistics KPIs, financial metrics, service-level indicators, and performance calculations.
- Power Query: Data cleaning, transformation, and preparation.
- Data Modelling: Structuring shipment, carrier, transportation, fleet, and product-category data for analytical reporting.
- Data Visualization: Applying appropriate visual techniques to communicate operational and financial performance.

### Interactive Reporting Features
The dashboards incorporate interactive filtering by:
- Year
- Transportation Mode
- Product Category
Users can explore operational performance across different reporting dimensions and investigate the factors influencing business outcomes.

### Final Perspective
LOGIQ demonstrates how Power BI can be used to transform logistics and transportation data into a connected performance management solution.
By combining shipment analytics, delivery reliability, fleet productivity, and transportation cost intelligence, the solution provides decision-makers with the visibility required to evaluate operational performance and identify areas for improvement.
