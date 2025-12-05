# NPM Malware Scanner & IOC Detector

This Python utility is designed to scan a specific directory for indicators of compromise (IOCs) related to malicious npm packages, specifically targeting campaigns similar to "Shai-Hulud v2".

It performs a dual analysis: checking installed dependencies against a known database of infected packages and scanning the filesystem for malicious artifacts.

## Credits & Data Source

The detection logic relies on a database of infected packages. The list of malicious packages and versions is sourced from the **[DataDog Indicators of Compromise](https://github.com/DataDog/indicators-of-compromise)** repository.

## Features

1.  **Dependency Analysis**: Runs `npm list --all --json` to inspect the full dependency tree (including nested dependencies) and compares it against a provided CSV blocklist.
2.  **Filesystem Artifacts**: Scans for known malicious file names (e.g., `setup_bun.js`, `cloud.json`, `truffleSecrets.json`).
3.  **Configuration Audits**:
    * Checks `.npmrc` files for suspicious authentication tokens.
    * Scans `.github/workflows` for malicious keywords (e.g., "Shai-Hulud", "Second Coming").

## Prerequisites

* **Python 3.x**
* **Node.js & npm**: The target machine must have `npm` installed and accessible in the system PATH to parse the dependency tree.

## CSV Database Format

The script requires a CSV file containing the list of infected packages. The format must match the following headers: `package_name`, `package_versions`, `sources`.

**Example `malware_db.csv`:**
```csv
package_name,package_versions,sources
02-echo,0.0.7,"datadog, helixguard"
@accordproject/concerto-analysis,3.24.1,"helixguard, socketdev"
```

## Usage

Save the python script as `scan_malware.py` and run it via the command line. You must provide the target directory to scan and the path to the CSV database.

```bash
python scan_malware.py --dir ./path/to/project --csv ./path/to/malware_db.csv
```

### Arguments

* `--dir`: The root directory of the project you want to scan.
* `--csv`: The path to the CSV file containing the malware definitions.

## Exit Codes

* **Exit Code 0**: No indicators of compromise were found.
* **Exit Code 1**: Security alerts were triggered (infected packages or suspicious files found) OR a critical error occurred (e.g., CSV not found).

## Disclaimer

This tool is a static analyzer provided for defensive purposes. While it covers specific indicators from recent campaigns, it does not guarantee the detection of all malware variants. Always verify findings manually.