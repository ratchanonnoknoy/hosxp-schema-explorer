# HOSxP Schema Explorer

A CLI tool for exploring and reverse engineering HOSxP database table structures directly from the terminal.

Designed for environments without a data dictionary, it allows you to inspect field names, data types, keys, indexes, comments, and sample values in a single command.

## Overview

Reverse-engineered the HOSxP database schema using SQL `DESCRIBE` and `information_schema` queries, analyzing 2,528+ tables and 1M+ patient records without a data dictionary, saving over THB 300,000 in training costs.

## Features

- **Table Structure Inspection:** Displays field names, data types, keys, NULL constraints, and comments.
- **Key Highlighting:** Highlights Primary Keys in yellow and commonly used join keys such as `hn`, `vn`, `an`, and `cid` in purple.
- **Sample Values:** Displays sample values for each field to help identify the meaning of abbreviated column names.
- **Index & Row Count:** Displays table indexes and estimated row counts.
- **Smart Table Suggestions:** Suggests similarly named tables when an incorrect table name is entered.
- **Privacy Mode:** The `--no-sample` option hides patient data when sharing your screen or presenting the tool.

## Requirements

- Python 3.9+
- MySQL / MariaDB database running HOSxP (read-only access is sufficient).

Install the required dependencies:

```bash
pip install pandas sqlalchemy pymysql rich
```

## Configuration

Configure the database connection by editing the settings at the top of the script or, preferably, by using environment variables:

```bash
export HOS_HOST=127.0.0.1
export HOS_USER=readonly_user
export HOS_PASSWORD=your_password
export HOS_DB=hos
```

> ⚠️ Never commit actual database passwords to GitHub. It is recommended to use a database account with `SELECT` privileges only.

## Usage

### 1. Explore Database Tables Using the Python CLI

Run the script to inspect HOSxP database tables:

```bash
# Display table structure along with sample values
python hos_desc.py

# Hide patient data (recommended when sharing your screen or presenting)
python hos_desc.py --no-sample
```

### SQL Queries

1. Open the `.sql` file containing the query you want to use.
2. Modify the table names or query conditions as needed.
3. Execute the query in your preferred SQL editor.

## Example Output

![terminal](https://res.cloudinary.com/dpa96jvla/image/upload/v1794484631/%E0%B8%AA%E0%B8%81%E0%B8%A3%E0%B8%B5%E0%B8%99%E0%B8%8A%E0%B9%87%E0%B8%AD%E0%B8%95_2026-11-12_185548_z49fl2.png)

## Privacy & Security

- The Sample column retrieves actual database values, which may include sensitive patient information such as names and national identification numbers. Never capture or share screenshots containing this information without enabling `--no-sample`.
- Images used in the README must contain anonymized data or be generated using `--no-sample`.
- Never upload actual patient data or database dumps to a public repository. Ensure compliance with Thailand's Personal Data Protection Act (PDPA).

## Project Structure

```text
hosxp/
├── hos_desc.py     # Main CLI script
├── sql/            # Frequently used SQL queries
└── README.md
```

## License

MIT
