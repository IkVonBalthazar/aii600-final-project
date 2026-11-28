# Data

## Source

UCI Machine Learning Repository — Phishing Websites Dataset.

https://archive.ics.uci.edu/dataset/327/phishing+websites

## License and Attribution

The dataset is licensed under Creative Commons
Attribution 4.0 International (CC BY 4.0).
Redistribution is permitted with appropriate attribution.

License: https://creativecommons.org/licenses/by/4.0/

Citation:
Mohammad, R. & McCluskey, L. (2012).
Phishing Websites [Dataset].
UCI Machine Learning Repository.
https://doi.org/10.24432/C51W2X

The dataset was exported to CSV for this project.

## Data File

- File name: `phishing_websites.csv`
- Format: CSV
- Observations: 11,055
- Predictive features: 30
- Target variables: 1
- Legitimate websites: 6,157 (55.69%)
- Phishing websites: 4,898 (44.31%)
- Missing values: 0

## Unit of Observation

Each observation represents an individual website instance described by engineered website characteristics and a classification label.

## Time Span

The dataset was donated to UCI on March 25, 2015.
The exact collection period is unknown.

The data was collected primarily from PhishTank,
MillerSmiles and Google search queries.

Individual website timestamps are unavailable.
## Download Instructions

The dataset is stored as an asset in the GitHub release tagged `data`.

Release:

https://github.com/IkVonBalthazar/aii600-final-project/releases/tag/data

Download the dataset from the project root using GitHub CLI:

```bash
gh release download data --dir data --repo IkVonBalthazar/aii600-final-project
```

## SHA-256 Checksum

File: `phishing_websites.csv`

```text
38c72ea368090468bc8f0b1bcf4d40d017ac3a34ba4be88f4223057fe0d7ba06
```

Verify the checksum in Windows PowerShell:

```powershell
Get-FileHash data\phishing_websites.csv -Algorithm SHA256
```

The notebook verifies the SHA-256 checksum before loading the dataset.

## Limitations

The historical dataset may not represent modern phishing techniques or current phishing prevalence. Identical feature vectors may occur across observations, potentially producing optimistic performance estimates under random data splitting.

The dataset is not committed directly to the Git repository.