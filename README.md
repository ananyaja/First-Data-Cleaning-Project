# Pharmacy Inventory & Sales Cleaning
**Author:** Ananyaja
**Goal:** Transform messy, manually entered business records into a "Machine-Ready" format.

## Problem Solved
The raw data contained several errors that would break a computer's ability to calculate totals:
* **Inconsistent Names:** 'ctc', 'Cuttack', and 'CUTTACK' were treated as different locations.
* **Formatting Ghosts:** Extra spaces in names prevented proper sorting.
* **Duplicate Entries:** Multiple entries for the same sale inflated revenue figures.

## Tools & Techniques Used
* **Microsoft Excel:** Utilised the paid desktop version for advanced data handling.
* **Formulas:** Applied `=PROPER(TRIM())` to standardize text.
* **Data Tools:** Used 'Remove Duplicates' to ensure data integrity.
* **Logic:** Built a mapping dictionary to handle abbreviations.

## Impact
This process reduces data entry errors and ensures that inventory levels are 100% accurate for business decision-making.
