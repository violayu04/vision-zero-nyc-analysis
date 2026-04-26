# Did Vision Zero Save Lives?

Measuring the causal impact of NYC's Vision Zero policy on traffic fatalities using difference-in-differences analysis.

## Overview

NYC launched Vision Zero in 2014 to eliminate traffic deaths through lower speed limits, intersection redesigns, and speed camera enforcement. This project tests whether the policy actually reduced fatalities by comparing NYC to control cities (Chicago, LA, Houston, Philadelphia) using 20 years of federal crash data (2005–2024).

## Key Findings

- **DiD estimate: -92 fatalities/year** attributable to Vision Zero
- NYC fatalities dropped 22% while control cities increased 16%
- Pedestrian deaths dropped 23% in NYC while controls rose 44%
- Placebo test (fake 2010 treatment) confirms no spurious effect

## Data

**NHTSA Fatality Analysis Reporting System (FARS)**  
https://www.nhtsa.gov/file-downloads?p=nhtsa/downloads/FARS/  
690,000 fatal crash records, 2005–2024 (20 yearly CSV files)

## Project Structure

```
├── ana_code/
│   └── VisionZeroAnalysis.scala    # DiD analysis, pedestrian subset, placebo test
├── etl_code/
│   └── viola/
│       └── Clean.scala             # Data cleaning and Hive table creation
├── profiling_code/
│   └── viola/
│       ├── CountRecs.scala         # Data profiling and distinct values
│       └── FirstCode.scala         # Mean/median/mode/stddev + date/binary cleaning
└── README.md
```

## How to Run
```bash
# 1. Upload FARS CSVs to HDFS
hdfs dfs -mkdir -p /user/<netid>/project/input
hdfs dfs -put accident_*.csv /user/<netid>/project/input/

# 2. Profile raw data
spark-shell --deploy-mode client -i CountRecs.scala

# 3. Clean data
spark-shell --deploy-mode client -i Clean.scala

# 4. Run stats + additional cleaning
spark-shell --deploy-mode client -i FirstCode.scala

# 5. Run DiD analysis
spark-shell --deploy-mode client -i VisionZeroAnalysis.scala
```

## Code Challenge

The 20 yearly FARS CSV files had incompatible schemas:
- 2005–2007: lowercase `latitude`/`longitud`
- 2008+: uppercase `LATITUDE`/`LONGITUD`
- 2015+: added ~40 text columns (STATENAME, CITYNAME, etc.)
- 2022–2024: UTF-8 BOM prefix on STATE column
- Columns like SP_LIMIT, DRUNK_DR disappeared in later years

Solution: load each year individually, normalize column names, select 23 common columns, union.