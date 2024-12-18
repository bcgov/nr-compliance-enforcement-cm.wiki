# Introduction to Data Exports

It is the current business process to request data exports on a scheduled basis from the complaint and case management systems:
- CEEB: Quarterly Exports on the first day of the new quarter for the previous quarter's data
- COS: Monthly Exports around the middle of the month for the previous month's data

This process may be replaced in the future with self service access via Metabase.   This page will describe the location of the exports and the process for running and distributing them.

The contents of this page contains information about case exports only.   For complaint management exports see: https://github.com/bcgov/nr-compliance-enforcement/wiki/Data-Exports

## Location of Exports

The data exports can be found in the /export directory

## Connecting to the Production Database 

See https://github.com/bcgov/nr-compliance-enforcement/wiki/Openshift

## Export of Scripts

### COS

* Execute cos_hwcr_case_export.sql
* Export the results to a CSV File.

### CEEB 

* Execute ceeb_quarterly_case_export.sql
* Export the results to a CSV File.

Note: Ensure that the 'Insert BOM' option is checked to provide proper encoding

![image](https://github.com/user-attachments/assets/d2a7b750-1f86-4397-97cf-473a2320a928)

## Manual Adjustments to Export

### COS

* Convert the results to an XLSX File.
* Password Protect the XLSX File (See Alec or Miwa for the scheme).
* Format the date column (Column G 'Outcome date) to be of type Date in the format YYYY-MM-DD

![image](https://github.com/user-attachments/assets/d279b098-4bb1-480b-a4a1-f103bf26e27d)

* Resize all the columns so that the whole thing is readable.   This can be done easily by highlighting all columns by clicking at the top left of the sheet, and then double clicking between column A and B

![image](https://github.com/user-attachments/assets/8953d3c5-484f-4834-8e28-9e489958e1d3)

* Save the file as <Month> <Year> Case data.xlsx

### CEEB

See https://github.com/bcgov/nr-compliance-enforcement/wiki/Data-Exports

## Delivery of Export

* Once the file has been password protected it can be emailed.