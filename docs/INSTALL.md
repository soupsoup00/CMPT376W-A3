# Install Guide

This guide assumes you have a basic understanding of CSV files and terminal usage. Ensure you have `Python 3.10` or later installed.

## **Step 1:** Download LogLens

Navigate to the [LogLens GitHub](https://github.com/soupsoup00/CMPT376W-A3) and download the zipped repository. Once downloaded, extract the zip to your desired location.

## **Step 2:** Navigate to the repository root

Take note of the file path of the extracted folder. Open your terminal and use the following command to navigate to the repository.

```bash
cd <path-to-extracted-folder>
```
This folder should contain the `loglens.py` file.

## **Step 3:** Confirm LogLens can run

If LogLens has been correctly installed the following command should print the list of valid options.

```bash
python loglens.py --help
```

If you do not get the expected result consider checking:
- You are in the repository root (See step 2)
- You have `Python 3.10` or later
- Your python could be aliased to py or python3, try using each instead of python in the previous command

## **Step 4:** Add your log CSV

Ensure your CSV file has column headers `timestamp`, `level`, `message` exactly.

Put your CSV file in the repository root.

```bash
python loglens.py --file <name-of-your-log.csv>
```

This command should output `Records matching ALL: <#-of-records>`.

If this is ran correctly you have successfully installed LogLens, consult the [README](../README.md) for further details on usage.
