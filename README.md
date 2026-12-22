# Lead Data Cleaner | Python Project

## Project Overview

This project focuses on cleaning and preprocessing lead data collected through different marketing channels.

The goal is to improve data quality by standardizing information, removing duplicate records, filtering invalid entries and generating a summary of leads by acquisition channel.

## Objectives

- Read lead data from a CSV file.
- Standardize names using title case.
- Remove unnecessary spaces and convert email addresses to lowercase.
- Identify and remove duplicate records based on email addresses.
- Discard records without an email address.
- Count leads by acquisition channel.
- Export the cleaned dataset to a new CSV file.

## Tools & Technologies

- Python
- Google Colab
- CSV module
- GitHub

## Project Structure

```text
limpiador_de_leads/
│
├── leads.csv
├── leads_limpios.csv
├── limpiador_leads.ipynb
└── README.md
```

## Results

| Metric | Result |
|---|---:|
| Initial leads | 20 |
| Duplicate records removed | 1 |
| Records without email removed | 1 |
| Final cleaned leads | 18 |

### Leads by acquisition channel

| Channel | Leads |
|---|---:|
| Instagram | 5 |
| Google Ads | 5 |
| Facebook | 4 |
| Email | 4 |
| **Total** | **18** |

## Key Learnings

Through this project, I practiced:

- Working with lists and dictionaries.
- Using loops and conditional statements.
- Cleaning strings with Python methods such as `strip()`, `lower()` and `title()`.
- Using sets to identify duplicate values.
- Reading and writing CSV files.
- Creating dictionaries to count categorical data.

## Author

Created as part of my Python and Data Analytics learning journey.
