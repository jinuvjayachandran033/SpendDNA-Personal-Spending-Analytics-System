# SpendDNA – Personal Spending Analytics System

SpendDNA is a Python notebook project that analyses bank and UPI transaction records. It prepares transaction data, identifies vendors, groups transactions into spending categories and summarises spending behaviour. It also looks at monthly and time-based patterns, flags unusually large transactions using category-level Z-scores, and checks a set of spending archetypes.

The project is built as a Jupyter Notebook and uses **Pandas** and **NumPy**. It does not use machine-learning models or plotting libraries.

## Project modules

1. **Transaction Parser** – loads the CSV, standardises common column names, removes duplicate rows and prepares dates, amounts and debit/credit types.
2. **Vendor Extractor** – uses a set of vendor names and description aliases to identify merchants in bank transaction descriptions.
3. **Category Tagger** – assigns transactions to spending categories based on the extracted vendor and transaction type.
4. **Spending Overview** – calculates income, debit outflow, net cash flow, savings-rate indicator and category/vendor summaries.
5. **Monthly Spending Trends** – compares activity across the months present in the selected dataset.
6. **Time-of-Day Analysis** – builds a category-by-hour summary and checks selected time windows. This section is skipped when usable time information is not available.
7. **Anomaly Detection** – calculates a Z-score within each debit category and flags transactions with `z_score > 2` for review.
8. **Spending Archetype Detection** – evaluates the nine quantitative archetype rules listed in the project brief, along with a separately defined bonus archetype.
9. **Final Printed Report** – prints a formatted report and saves the same text to `SpendDNA_Report.txt`.

## Files

For the official project run, keep the notebook and the supplied CSV together:

```text
SpendDNA/
├──Screenshots
datasets/
└── rahul_transactions.csv
├── SpendDNA_Jinu.ipynb
├── README.md
└── SpendDNA_Report.txt
```

The notebook also checks a `datasets/` folder if the CSV is not found beside the notebook. The default input is `rahul_transactions.csv`, as required for the graded project. The optional CSV-format adapter is an extension; it is not a replacement for the official dataset.

## Requirements

- Python 3.10 or later is recommended.
- Jupyter Notebook, JupyterLab or a notebook environment in Visual Studio Code.
- Pandas
- NumPy

Install the required packages from a terminal:

```bash
python -m pip install pandas numpy notebook
```

Start Jupyter Notebook with:

```bash
jupyter notebook
```

Open `SpendDNA_Jinu_Reviewed_ReportExport.ipynb` and run the cells from top to bottom.

## Selecting a CSV file

The input filename is set near the beginning of the notebook:

```python
DATA_FILE = "datasets/rahul_transactions.csv"
```

For the official assessment, leave this as `rahul_transactions.csv`. For an optional test with another statement, change the value to the other CSV filename and place that file beside the notebook or inside the `datasets/` folder.

The input adapter recognises common alternatives for fields such as:

- Date: `Date`, `Transaction Date`, `Value Date` or similar.
- Description: `Description`, `Narration`, `Remarks`, `Particulars` or similar.
- Transaction type: `Type`, `Transaction Type`, `DR/CR` or similar.
- Amount: `Amount` or equivalent.
- Separate debit and credit amounts: columns such as `Debit (INR)` and `Credit (INR)`.

The minimum information needed is a transaction date, a description, an amount and a way to identify whether the transaction is a debit or a credit. The adapter can derive the transaction type from separate Debit and Credit columns. It can also infer direction from a signed Amount column when the file contains both negative and positive amounts. If the direction cannot be identified safely, the notebook stops with an error rather than guessing.

Time, balance, payment mode and reference fields are optional. If no usable time information is available, the time-of-day analysis is reported as unavailable. Different banks may use descriptions and layouts that need additional column aliases or vendor-mapping rules; an unfamiliar file may therefore need a small manual adjustment before analysis.

## Categories

The current vendor mapping uses these categories:

- Food Delivery
- Quick Commerce
- E-commerce
- Transport
- Cafe
- Restaurants
- Subscriptions
- Utilities
- Groceries
- Investments
- Fuel
- Entertainment
- Personal Transfer
- Cash Withdrawal
- Income (for credit transactions)
- Other / Unclassified (when a debit vendor is not covered by the mapping)

Vendor extraction and categorisation are rule-based. They depend on the aliases defined in the notebook. Review the unidentified descriptions and `Other / Unclassified` transactions when using a new bank statement, and update the mapping where appropriate.

## Analysis notes

- **Anomalies:** a transaction is flagged when its category-level Z-score is greater than 2. A flagged transaction is unusual relative to transactions in the same category; it is not proof of fraud or an error.
- **Savings-rate indicator:** the notebook calculates `(total credits - total debits) / total credits * 100`. Total debits include investments, transfers and cash withdrawals. Interpret this as a dataset-level cash-flow indicator, not necessarily a complete measure of personal savings.
- **Subscription archetype:** the rule counts distinct vendors mapped to `Subscriptions`. A vendor appearing in that category does not, by itself, prove that payments are recurring subscriptions. Check the descriptions and mapping when interpreting this result.
- **Archetypes:** all nine rules listed in the brief are evaluated, even though one heading in the brief refers to eight archetypes. The bonus archetype is reported separately.
- **Dataset-dependent results:** category shares, anomaly counts, time patterns and qualified archetypes depend on the transactions supplied. They are not expected to be identical for every CSV.

## Output

After the final report cell runs, the notebook:

1. displays the formatted SpendDNA report in the notebook output; and
2. writes a text copy named `SpendDNA_Report.txt` to the notebook's current working directory.

The report includes a financial summary, leading categories and vendors, a monthly Food Delivery view, selected time patterns, the highest-scoring anomalies, qualified archetypes and key observations. If a section cannot be calculated from the selected CSV, the report indicates that the information is unavailable.

## Data and privacy

The official project CSV is used for the assessed run. If you test the optional CSV adapter with a personal bank statement, use a redacted copy where possible. Do not commit account numbers, personal transaction descriptions, balances or other sensitive financial information to a public repository. The notebook uses the transaction descriptions during processing to identify vendors and categories, so review the data before sharing the notebook or its outputs.

## AI assistance

AI assistance was used for selected debugging, code review and CSV-compatibility improvements. The notebook's rules, vendor mappings, outputs and interpretations should be checked by the project author. The author should be able to explain the processing steps and verify the results before submission.

## Project details

- **Project:** SpendDNA – Personal Spending Analytics System
- **Project type:** Minor Project / Internship Project
- **Department:** Artificial Intelligence and Data Science
- **Developed by:** Jinu J Chandran

Update the batch and submission details in the notebook before submitting the project.
