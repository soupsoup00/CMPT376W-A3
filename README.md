# LogLens

LogLens is a program that provides additional context when debugging by counting records in a CSV log file. LogLens is useful for developers, IT staff and others who work with CSV log files. For install information please see [install information](./docs/INSTALL.md).

## Requirements

Must have `Python 3.10` or later. No other third party dependancies.

## Usage

All commands must be run from the repository root (where `loglens.py` is located).

**NOTE:** CSV column headers must be exactly `timestamp`, `level`, and `message`.

### Syntax
```
python loglens.py --file <path-to-csv>
```

### Arguments

| Argument | Required? | Expected Input | Description |
| --- | --- | --- | --- |
| `--file` | YES | Path to a CSV file | Specifies the log file to read |
| `--level` | NO | `INFO`, `WARN`, or `ERROR`| Specifies what level of record to count (counts all by default) |
| `--help` | NO | - | Lists all valid command-line options |

### Example Usage

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```
## Questions
For any further questions or support, please create an issue on this GitHub repository. Do not include any private log data in your issue. Describe the problem and if you include an example ensure it is sanitized first.