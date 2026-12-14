# SWYNEX – ADVANCED EXCEL MIS INTERNSHIP

## TASK 02: BUILD FORMULAS AND POWER QUERY

### 1. Project Overview
This project focuses on creating a team-wise operations reporting workbook using Microsoft Excel formulas and Power Query. The dataset contains 160 records and 6 fields.

### 2. Objective
To summarize operational data by team using SUMIFS formulas and Power Query Group By operations, and validate the results using different test cases.

### 3. Tools Used
- Microsoft Excel
- Excel Formulas (SUMIFS, SUM, COUNTA)
- Power Query
- CSV Files
- Excel Tables
- Windows Snipping Tool

### 4. Input Data
- Input file: practice-data.csv
- Data dictionary: data-dictionary.csv
- Fields: record_id, date, team, target, actual, cost
- Total records: 160
- Total fields: 6

### 5. Workflow
1. Imported the supplied practice dataset into Excel.
2. Reviewed the fields and their data types.
3. Created formula-based team-wise summaries using SUMIFS.
4. Created a Power Query summary using Group By and aggregation operations.
5. Compared formula and Power Query results.
6. Performed normal input, empty input and constraint violation tests.
7. Recorded expected results, observed results and evidence.
8. Documented assumptions and limitations.

### 6. Output
The workbook contains a formula-based summary and a Power Query team-wise summary for Operations, Sales and Support.

### 7. Validation
- T01 – Normal Input: 160 records and team-wise totals matched.
- T02 – Empty Input: Formula totals returned zero and Power Query returned zero rows.
- T03 – Constraint Violation: Marketing was identified as INVALID.

### 8. Assumptions
The project uses the supplied practice dataset. Team-wise reporting is based on the team field. Numeric fields are aggregated as numeric values. Units are not assumed where they are not specified. Synthetic data is used for validation testing.

### 9. Limitations
The project uses a simulated dataset and does not represent a real client engagement. Currency or measurement units are not specified. The T03 formula flags invalid team names but does not automatically remove records.

### 10. Original-to-Output Workflow
- Original input: practice-data.csv
- Formula output: Formula_Summary sheet
- Power Query output: PowerQuery_Summary sheet
- Testing output: Test Cases Check Validity sheet
- Validation record: Validation sheet
- Documentation: Assumptions and README sheets

### 11. Conclusion
The project demonstrates team-wise operations reporting using SUMIFS and Power Query. Three validation scenarios were performed and their results were documented with supporting evidence.

**Note:** Synthetic test data used for validation purposes.