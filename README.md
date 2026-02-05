# CIS 9440 Data Warehouse ETL Project

## Overview
This repository contains a comprehensive ETL (Extract, Transform, Load) project for NYC 311 Service Request data analysis, developed as part of CIS 9440 Data Warehouse course.

## Project Description
This data warehouse project analyzes NYC 311 service requests from 2023-2024, integrating spatial data to provide insights into service request patterns across different zip codes and boroughs.

## Repository Contents

### Data Processing
- `311Data (All Data from 2023 to end of 2024).ipynb` - Main ETL notebook processing complete dataset
- `311Data (Sample of 1000 records).ipynb` - Sample data processing for testing/demonstration

### Spatial Data Files
- `nyzd.shp` - Shapefile containing NYC zip code boundaries
- `nyzd.shx` - Shapefile index
- `nyzd.dbf` - Shapefile attribute data
- `nyzd.prj` - Shapefile projection information

### Data Files
- `Spatial Data.xlsx` - Spatial reference data
- `Spatial Join 311.xlsx` - Combined 311 data with spatial information

### Documentation
- `cis_9440_group_3_final project report.docx` - Complete project report
- `cis_9440_group_3_ETL Progamming_final.docx` - ETL implementation documentation
- `Milestone 1 - Project Proposal Team 3.docx` - Initial project proposal
- `Milestone 2 - Datasource and KPIs.docx` - Data sources and KPI definitions

## Technologies Used
- Python (Jupyter Notebooks)
- Pandas for data manipulation
- Geospatial libraries for spatial analysis
- Excel for data storage and visualization

## Project Milestones
1. **Project Proposal** - Initial scope and objectives
2. **Data Source & KPIs** - Identified data sources and key performance indicators
3. **ETL Implementation** - Developed extraction, transformation, and loading processes
4. **Final Report** - Comprehensive analysis and findings

## Setup Instructions

### Prerequisites
- Python 3.x
- Jupyter Notebook
- Required Python libraries (install via requirements.txt if available):
  ```bash
  pip install pandas geopandas openpyxl shapely
  ```

### Running the Notebooks
1. Clone this repository
2. Install required dependencies
3. Open Jupyter Notebook
4. Run the desired notebook file

## Data Sources
- NYC 311 Service Request Data (2023-2024)
- NYC Zip Code Spatial Data

## Team Information
- **Course**: CIS 9440 - Data Warehouse
- **Team**: Group 3
- **Project Type**: ETL Data Warehouse Implementation

## License
This project was created for educational purposes as part of coursework.

## Contact
For questions or more information about this project, please refer to the project documentation included in this repository.
