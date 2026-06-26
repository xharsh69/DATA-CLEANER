# Data Cleaner

A simple and powerful Python OOP-based data cleaning tool built with Pandas.

## Features

* Remove duplicate rows
* Fill missing values
* Standardize column names
* Display dataset information
* Method chaining support
* Easy to extend with additional cleaning operations

## Installation

```bash
pip install pandas
```

## Usage

```python
import pandas as pd
from data_cleaner import DataCleaner

data = {
    " Name ": ["Harsh", "Aman", "Harsh", None],
    " Age ": [20, 21, 20, 22],
    " City ": ["Jaipur", "Delhi", "Jaipur", None]
}

df = pd.DataFrame(data)

cleaner = DataCleaner(df)

cleaned_df = (
    cleaner
    .standardize_columns()
    .remove_duplicates()
    .fill_missing_values("Unknown")
    .get_data()
)

print(cleaned_df)
```

## Project Structure

```text
project/
│
├── data_cleaner.py
├── main.py
├── README.md
└── requirements.txt
```

## Example Output

```text
      name      age     city
0    Harsh       20   Jaipur
1     Aman       21    Delhi
3  Unknown       22  Unknown
```

## Methods

| Method                | Description                  |
| --------------------- | ---------------------------- |
| remove_duplicates()   | Removes duplicate rows       |
| fill_missing_values() | Fills missing values         |
| standardize_columns() | Cleans column names          |
| show_info()           | Displays dataset information |
| get_data()            | Returns cleaned DataFrame    |

## Technologies Used

* Python
* Pandas
* Object-Oriented Programming (OOP)

## Future Improvements

* Outlier Detection
* Data Type Conversion
* Automatic Data Reports
* Logging System
* Data Validation Rules

## Author

Harsh Raj

Learning Data Analysis, Machine Learning, and Artificial Intelligence.
