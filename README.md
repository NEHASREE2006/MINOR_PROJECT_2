SpendDNA is my Minor Project 2 at Unlox Academy, focused on decoding 6 months of transaction data into a structured financial behavior report.
The project demonstrates data cleaning, anomaly detection, vendor/category tagging, and behavioral archetype generation using Python & Pandas.

🔑 Features
Transaction Parser: Cleans messy date/time formats, currency symbols, and duplicate entries.

Vendor Extractor: Maps raw descriptions (Swiggy, Zomato, Amazon, etc.) into canonical vendor names.

Category Tagger: Groups vendors into categories like Food Delivery, Quick Commerce, E‑commerce, Investments.

Financial Stats: Calculates credits, debits, net change, and savings rate.

Monthly Trend: Tracks food delivery spend across Jan–Jun 2024.

Anomaly Detection: Flags outlier spends using z‑score (3+ stddev).

Spending Archetypes: Labels behaviors like The Foodie, The Shopaholic, The YOLO Spender.

Final Report: Prints a structured SpendDNA report in the format required by Unlox Academy
