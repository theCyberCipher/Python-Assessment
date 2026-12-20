Python Projects Collection
Name: Himanshu Deo 
ERP: RU-25-10583

About This Repository
This repository contains a set of Python programs that cover core programming topics: input validation, number theory, object-oriented design, file handling, data processing, and data visualization. Each program is a standalone script. Files are named by their question number (q1_1, q2_3, and so on), so each file maps to one task.

Projects
Q1: Basics and Text Processing
File	Description	Key Concepts
q1_1_number_suite.py	Menu-driven number tool: prime check and prime factorization, Armstrong and palindrome check, GCD and LCM (Euclid's algorithm), and a numeric pyramid.	Functions, loops, input validation, type casting
q1_2_text_forensics.py	Analyzes a paragraph (word, sentence, and character counts, palindromes, reversed text) and masks emails and phone numbers. Also audits a password against five rules.	Strings, regular expressions, str methods, slicing
Q2: Interactive Applications
File	Description	Key Concepts
q2_1_retail_billing.py	Retail point-of-sale app: inventory display, cart, and invoice with tiered discount, GST, and promotion tracking.	Dictionaries, sets, modules, math.ceil
q2_3_scientific_calculator.py	Command-line calculator with arithmetic, power, square root, logarithm, and trig functions, plus session history and error handling.	Custom exceptions, try/except/else/finally, history lists
Q3: Object-Oriented Programming
File	Description	Key Concepts
q3_1_bank_account.py	Banking system with accounts, deposits, withdrawals, transfers, interest, and transaction history.	Classes, encapsulation, properties, class and static methods
q3_2_payroll_system.py	Payroll calculator for full-time, part-time, and intern employees, with a salary report.	Inheritance, polymorphism, method overriding
Q4: File Handling and Data Pipelines
File	Description	Key Concepts
q4_1_log_analyzer.py	Generates a server log, parses it, writes a summary report, and appends an audit entry.	File modes w, r, a; Counter; random
q4_2_etl_pipeline.py	Extract-transform-load pipeline: writes a CSV, filters and summarizes it, and exports JSON, XML, and HTML.	csv, json, xml.etree, defaultdict
Q5: Data Analysis and Visualization
File	Description	Key Concepts
q5_2_student_charts.py	Generates student marks data, computes totals and grades, and saves a bar chart, a pie chart, and a histogram.	pandas, NumPy, Matplotlib
q5_3_business_dashboard.py	Builds a 2x2 executive dashboard (line, scatter, bar, and histogram plots) from simulated sales data.	Subplots, formatters, colormaps
Requirements
Python 3.10 or higher
Q1 to Q4 use only the standard library.
Q5 requires third-party packages:
pip install numpy pandas matplotlib
Note: q2_1_retail_billing.py imports a helper module named billing_utils. Place billing_utils.py in the same folder as this file, or the program will fail with ModuleNotFoundError.

Usage
Each file runs on its own. Most are interactive and read input from the keyboard:

python q1_1_number_suite.py
python q2_3_scientific_calculator.py
python q5_3_business_dashboard.py
Programs that write files (such as q4_1_log_analyzer.py and the Q5 scripts) save their output in the current working directory.

Repository Structure
repository/
├── q1_1_number_suite.py
├── q1_2_text_forensics.py
├── q2_1_retail_billing.py
├── q2_3_scientific_calculator.py
├── q3_1_bank_account.py
├── q3_2_payroll_system.py
├── q4_1_log_analyzer.py
├── q4_2_etl_pipeline.py
├── q5_2_student_charts.py
├── q5_3_business_dashboard.py
└── README.md
Author
Mohit Raj ERP: RU-25-10839

License
[Specify the license, e.g., MIT, or remove this section]
