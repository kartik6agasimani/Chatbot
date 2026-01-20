# Fund Data Chatbot

A simple **Streamlit-based chatbot application** that allows users to ask questions about fund trades and holdings data using natural language queries.

The app loads CSV data, analyzes it using Pandas, and displays answers interactively through a web UI.

---

##  Features

- View total number of trades and holdings
- Display full or partial trade/holding data
- Analyze fund performance (Year-to-Date P&L)
- Calculate:
  - Total allocation fees by fund
  - Market value by custodian
  - Profit & Loss by strategy
- Validates questions and rejects irrelevant queries

---

##  Project Structure

.
├── app.py
├── chatbot.py
├── data/
│   ├── trades.csv
│   └── holdings.csv
├── requirements.txt
└── README.md

---

##  Installation

```bash
pip install -r requirements.txt
```

---

##  Running the App

```bash
streamlit run app.py
```

---

## Example Questions

- Total number of trades
- Total number of holdings
- Show all trades
- List holdings
- Which fund performed better
- Total amount of fees
- Market value by custodian
- Sum of all profit and loss by strategy
