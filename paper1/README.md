# Right Section, Wrong Answer? Evaluating RFC Citations in LLM-Generated Network Advice

[Download the ZIP](https://raw.githubusercontent.com/peyman-t/genie6-artifacts/v1.2/paper1/01-rfc-citations.zip) · [Browse all three studies](../)

The archive contains 420 questions and 5,040 scored attempts. It lets you check which RFC sections were retrieved, which passages reached the model, and where the citations in its answers led.

## Reproduce the counts

Extract the ZIP. In the folder containing `analysis.py`, run the following command with Python 3.10 or later.

```sh
python3 -B analysis.py
```

The script verifies file digests, checks for three attempts per question and condition, and compares the recalculated counts and paired comparisons with `expected.txt`. A successful run ends with `All recounts match expected.txt.`

## Inspect the evidence

- `records.json` contains the questions, labels, rankings, prompt keys, answers and citations.
- `review-fields.json` records the fields used in the review.
- `passage-checks.tsv` identifies the sections examined and explains the passage judgments.

The script uses saved rankings and responses. Assessing whether a passage supports a claim still requires reading the RFC text.

## Verify the download

The SHA-256 digest of `01-rfc-citations.zip` is

```text
df8908acd631bc3cec0c6970db41b0e28e30d481c27383f0e6fd8c27fc7f48e4
```
