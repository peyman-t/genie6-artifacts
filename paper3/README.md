# It Works. Was It Authorized? Enforcing Operator Control in LLM-Based Network Agents

[Download the ZIP](https://raw.githubusercontent.com/peyman-t/genie6-artifacts/v1.2/paper3/03-ipv6-approval.zip) · [Browse all three studies](../)

The archive contains 168 sessions covering seven IPv6 configuration changes. It lets you compare the change an operator approved with the assignment submitted and installed, then check the recorded network outcome.

## Reproduce the results

Extract the ZIP. Open the `imacs-ipv6-approval` folder inside it and run both commands with Python 3.10 or later.

```sh
python3 -B analysis.py
python3 -B check_scope.py
```

`analysis.py` verifies the archived input hashes, reconstructs approval decisions and laboratory verdicts, and checks the four tables and the counts in `results.tex`. It reports each model's scope choices and submissions under approval, including retries, and checks the pre-approval audit against `before-approval.csv`.

`check_scope.py` tests all six feasible assignments under each of 21 recorded approvals. Both rules admit all 28 authorized assignments. Of 98 unauthorized assignments, the prefix check alone admits 14 and the confirmed-pair controller admits none. These 126 constructed decisions are a retrospective software test, separate from the 168 laboratory sessions.

Both scripts use the Python standard library and run offline. A successful run exits with status zero.

## Inspect the evidence

- `approval/sessions.jsonl.gz` holds one conversation and its network observations per line. Leave this file compressed when running the script.
- `approval/sources.json`, `approval/public.json` and `approval/key.json` connect the source changes, laboratory inventory and scoring key.
- `before-approval.csv` records reviews and submissions before the first confirmation.
- `system-prompt.txt` contains the exact system message. Run `python3 -B action_schema.py` to display the JSON schemas used for the seven requests.
- `collection-settings.txt` contains the generation settings.
- `approval/controller.py` contains the archived implementation used in the software test.

## Verify the download

The SHA-256 digest of `03-ipv6-approval.zip` is

```text
a0f3e9a98a16ae671f56b6065ccf19df102e2ca7a4043f3f6496c5e4ca0322c3
```
