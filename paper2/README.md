# Clarification Delivery and Semantic Fidelity in LLM-Based Network Configuration Assistants

[Download the ZIP](https://raw.githubusercontent.com/peyman-t/genie6-artifacts/v1.0/paper2/02-clarification-fidelity.zip) · [Browse all three studies](../)

The archive lets you trace a clarification question from the model's first draft through validation and repair. It includes the requests, original drafts, retries, and recorded follow-up outcomes.

## Reproduce the results

Extract the outer ZIP. Leave `inputs.zip` compressed beside `analysis.py`. In that folder, run the following command with Python 3.9 or later.

```sh
python3 -B analysis.py inputs.zip
```

The script prints the counts and checks the six LaTeX files used for Tables III–VII and Figure 2. It uses recorded validation and laboratory outcomes.

## Inspect the comparisons

- `first-turns.csv` covers 135 local first turns across incomplete and fully specified requests.
- `paired-links.csv` compares 294 statements across 21 trials in which both repair strategies succeeded.
- `policy-audit.csv` records 33 cases where the request specified which endpoint could initiate traffic. It includes summary excerpts.

To regenerate the three CSV files in a separate folder, run the following command.

```sh
python3 -B analysis.py inputs.zip --audit-dir checked --export checked/paired-links.csv
```

## Verify the download

The SHA-256 digest of `02-clarification-fidelity.zip` is

```text
0960d736a6b3389191fa55dba7177173877576dedcc3e92778704c6fdf548088
```
