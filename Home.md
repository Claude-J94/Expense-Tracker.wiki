# 1. Home
# 💸 Expense Tracker

Welcome to the Expense Tracker Wiki!  
This app helps you log, view, and manage your personal expenses easily with a PyQt5 desktop interface.

Start by visiting the [Getting Started](./Getting-Started) page.

# 2. Getting Started

# 🚀 Getting Started

### ✅ Requirements
- Python 3.7+
- pip
- PyQt5

### 🔧 Installation

```bash
git clone https://github.com/your-username/expense-tracker.git
cd expense-tracker
pip install PyQt5
python app.py

---


### 3. **Features**

# ✨ Features

- Add expenses with date, category, amount, and description
- Modify existing entries
- Delete selected expenses
- View summary reports
  - Total spend
  - Category-wise spend
- Data stored in a human-readable CSV file




# 4.How It Works

# ⚙️ How It Works

The app uses PyQt5 to create a GUI that interacts with a CSV file.

- When you **add** an expense, it appends a row to `expenses.csv`.
- When you **modify** an entry, it updates the selected row in the file.
- When you **delete**, it removes that row from the file.
- The **summary** is calculated by reading all entries and grouping by category.

The UI is built using:
- `QLineEdit` for input fields
- `QTableWidget` for displaying data
- `QPushButton` for interaction
- `QMessageBox` for alerts








# 5. FAQ

# ❓ FAQ

### Can I use this without internet?
> Yes! It's a local desktop app and stores everything on your computer.

### Does it support filtering or charts?
> Not yet. Those are planned features. You’re welcome to contribute!

### Can I export the data?
> Yes. The data is already in a `.csv` file which opens in Excel or Google Sheets.



