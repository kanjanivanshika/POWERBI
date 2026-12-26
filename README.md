## 🛫SkyTrack – Airline Operations & Flight Delay Analytics Dashboard

## Project Objective

The objective of this project is to develop an interactive Power BI dashboard that analyzes airline operations, flight performance, delays, cancellations, passenger activity, and revenue. The dashboard helps monitor airline performance, identify delay patterns, evaluate operational efficiency, and understand revenue trends across airlines, airports, and time periods. It provides meaningful insights to support data-driven decision-making and improve overall airline operations.

## Dataset Description

The project uses airline flight data covering flight schedules, airline information, departure and arrival details, delays, cancellations, passenger activity, and revenue-related information.

### Dataset Columns

The dataset includes the following key fields (depending on the available dataset):

| Column | Description |
|---|---|
| Flight ID | Unique identifier assigned to each flight |
| Airline | Name of the airline operating the flight |
| Flight Number | Unique flight number |
| Origin Airport | Airport from which the flight departs |
| Destination Airport | Airport where the flight arrives |
| Flight Date | Date of the scheduled flight |
| Flight Year | Year in which the flight operates |
| Flight Month | Month in which the flight operates |
| Departure Time | Scheduled or actual departure time |
| Arrival Time | Scheduled or actual arrival time |
| Departure Delay | Delay recorded during departure |
| Arrival Delay | Delay recorded during arrival |
| Flight Duration | Total time taken to complete the flight |
| Flight Status | Indicates whether a flight was on time, delayed, or cancelled |
| Cancellation Status | Indicates whether a flight was cancelled |
| Passenger Count | Number of passengers travelling on a flight |
| Ticket Price | Price of an individual flight ticket |
| Total Revenue | Revenue generated from flight operations |

## Project Overview

The Power BI report helps airline management understand:

- Overall flight operations and airline performance
- Total flights and flight distribution across airlines
- Departure and arrival delay patterns
- Flight cancellation trends and performance
- Airline-wise operational efficiency
- Airport-wise flight distribution and performance
- Monthly and yearly flight trends
- Passenger activity and travel patterns
- Revenue generation and financial performance
- Comparison of airline performance across different routes and time periods

# Page 1 — Executive Overview

**Cards**

- Total Flights
- On-Time Flights
- Delayed Flights
- Cancelled Flights
- On-Time Performance %
- Average Departure Delay

**Visuals**

- Flight Distribution by Airline – Clustered Column Chart
- Flight Status Distribution – Donut Chart
- Monthly Flight Trends – Line Chart
- Top 10 Origin Airports by Flights – Bar Chart
- Flight Distribution by Destination Airport – Bar Chart

**Slicers**

- Airline Name
- Origin Airport
- Destination Airport
- Flight Year

**Purpose:** Provide an overall summary of airline operations by analyzing flight volume, flight status, delays, cancellations, and airline performance.

# Page 2 — Flight Performance & Delay Analysis

**Cards**

- Total Delayed Flights
- Average Departure Delay
- Average Arrival Delay
- On-Time Performance %
- Total Cancelled Flights

**Visuals**

- Average Departure Delay by Airline – Clustered Bar Chart
- Average Arrival Delay by Airline – Clustered Column Chart
- Monthly Delay Trends – Line Chart
- Flight Cancellation by Airline – Donut Chart
- Flight Performance by Airport – Matrix
- Delay Distribution by Flight Status – Stacked Column Chart

**Slicers**

- Airline Name
- Origin Airport
- Destination Airport
- Flight Month

**Drill-Through Analysis**

- Airline-wise Flight Performance
- Airport-wise Delay Analysis
- Route-wise Flight Delay Details

**Purpose:** Analyze flight delays, cancellations, and airline performance to identify operational issues and understand factors affecting flight punctuality.

# Page 3 — Revenue & Operational Analysis

**Cards**

- Total Revenue
- Average Ticket Price
- Total Passengers
- Revenue per Flight
- Total Flights Operated

**Visuals**

- Revenue by Airline – Clustered Column Chart
- Monthly Revenue Trends – Line Chart
- Passenger Distribution by Airline – Donut Chart
- Revenue by Origin Airport – Bar Chart
- Revenue by Destination Airport – Bar Chart
- Airline-wise Revenue vs Passenger Count – Scatter Chart

**Slicers**

- Airline Name
- Origin Airport
- Destination Airport
- Flight Year
- Flight Month

**Interactive Features**

- Drill-Down Analysis – Year to Month
- Drill-Through Analysis – Airline-wise Revenue Details
- Bookmarks – Switch between Revenue and Passenger Analysis

**Purpose:** Evaluate airline revenue, passenger activity, and operational performance to understand financial trends and compare airline contributions.

## Tools & Technologies

- Power BI – Dashboard development and data visualization
- Power Query – Data cleaning and transformation
- DAX – Measures, KPIs, and analytical calculations
- Excel/CSV – Dataset storage and data preparation

## Key Power BI Features

- Interactive Slicers and Filters
- Drill-Down
- Drill-Through
- Bookmarks
- Tooltips
- KPI Cards
- Data Modeling and Relationships
- DAX Measures
- Interactive Data Visualizations

## Project Outcome

Developed an interactive three-page Power BI dashboard to analyze airline operations, flight delays, cancellations, passenger activity, and revenue performance. The dashboard provides insights into airline efficiency, flight trends, operational challenges, and revenue distribution to support better business decision-making.
