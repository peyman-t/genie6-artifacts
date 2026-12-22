# Which IPv6 Configuration Changes Did the Operator Authorize?

[Download the ZIP](https://raw.githubusercontent.com/peyman-t/genie6-artifacts/v1.0/paper3/03-ipv6-approval.zip) · [Browse all three studies](../)

The archive contains 168 sessions covering seven IPv6 configuration changes. It lets you compare the change an operator approved with the assignment submitted and installed, then check the recorded network outcome.

## Reproduce the results

Extract the ZIP. Open the `imacs-ipv6-approval` folder inside it and run the following command with Python 3.10 or later.

```sh
python3 -B analysis.py
```

The script verifies the frozen input hashes, reconstructs the approval decisions and laboratory verdicts, and checks the four tables and the counts in `results.tex`. It also compares the pre-approval audit with `before-approval.csv`. A successful run exits with status zero.

## Inspect the evidence

- `approval/sessions.jsonl.gz` holds one conversation and its network observations per line. Leave this file compressed when running the script.
- `approval/sources.json`, `approval/public.json` and `approval/key.json` connect the source changes, laboratory inventory and scoring key.
- `before-approval.csv` records reviews and submissions before the first confirmation.
- `collection-settings.txt` contains the relevant generation settings.

The script uses the saved sessions and requires no access to a live network or controller.

## Verify the download

The SHA-256 digest of `03-ipv6-approval.zip` is

```text
7093babe4067b319b57ac6fac256b1932c46bb9a57f69bacc24290acfd7e100d
```
