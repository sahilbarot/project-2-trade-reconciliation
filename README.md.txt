# Project 2 — Trade Reconciliation Tool

## What This Does
Compares trade data between two systems (internal vs broker),
identifies mismatches, and generates an exception report.

## Business Context
Reconciliation is done every morning in fund operations,
capital markets, and IFSC/GIFT City back-office teams.
This tool automates what analysts do manually in Excel.

## Tools
Python · pandas · openpyxl

## Key Features
- Finds matched vs unmatched trades across two systems
- Flags price discrepancies with % difference
- Identifies trades missing from either system
- Exports full exception report to Excel

## Files
- trade_reconciliation.ipynb — full Python notebook
- trade_reconciliation_report.xlsx — sample output report